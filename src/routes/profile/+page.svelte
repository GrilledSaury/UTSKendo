<script>
  import { onMount } from 'svelte'
  import { deleteDoc, doc, getDoc, serverTimestamp, setDoc, Timestamp, updateDoc } from 'firebase/firestore'
  import { goto } from '$app/navigation'
  import { page } from '$app/state'
  import Swal from 'sweetalert2'
  import { AIcon } from 'ace.svelte'
  import { mdiHome, mdiArrowLeft, mdiClose } from '@mdi/js'
  import { httpsCallable } from 'firebase/functions'
  import { db, functions } from '$lib/firebase'
  import { userProfile, useProfile } from '$lib/stores'
  import { online } from '$lib/sync'
  import { PERMISSIONS, defaultMembershipExpiry, isMemberOn, dateInputToDate } from '$lib/club'

  // /profile is your own profile; /profile?uid=… is someone else's (opened from the Users page)
  const profileId = page.url.searchParams.get('uid') || $userProfile.uid
  const isSelf    = profileId === $userProfile.uid
  const myPerms   = $userProfile.permissions ?? []
  const canGrant  = myPerms.includes('admin')
  const canEdit   = isSelf || canGrant || myPerms.includes('users')   // name, second email, phone
  const canEditMembership = myPerms.includes('users')

  let loading     = $state(true)
  let saving      = $state(false)
  let name        = $state('')
  let email       = $state('')
  let email2      = $state('')
  let phone       = $state('')
  let permissions = $state([])

  // Membership: null = no record; memberExpiry is the date input's 'YYYY-MM-DD'
  let membership   = $state(null)
  let memberExpiry = $state(defaultMembershipExpiry())
  let savingMember = $state(false)

  // Delete user (admin only, never yourself): a modal shows everything about the account first
  const canDelete = canGrant && !isSelf
  let delOpen   = $state(false)
  let delInfo   = $state(null)    // { checkins, created, lastSignIn, hasAccount } from the server
  let delError  = $state('')
  let deleting  = $state(false)
  const deleteUserFn = httpsCallable(functions, 'deleteUser')

  const fmtWhen = s => s ? new Date(s).toLocaleString('en-AU', { day: 'numeric', month: 'short', year: 'numeric', hour: 'numeric', minute: '2-digit' }) : '—'
  const permLabels = () => permissions.map(k => PERMISSIONS.find(p => p.key === k)?.label ?? k).join(', ') || 'None'
  const memberText = () => !membership ? 'Not a member'
    : `${isMemberOn(membership) ? 'Active' : 'Expired'} — expires ${fmtExpiry(membership)}`

  async function openDelete() {
    if (!$online) { Swal.fire('You are offline', 'Reconnect and try again.', 'warning'); return }
    delOpen = true; delInfo = null; delError = ''
    try {
      delInfo = (await deleteUserFn({ uid: profileId, preview: true })).data
    } catch (err) {
      delError = err.message
    }
  }

  async function confirmDelete() {
    deleting = true
    try {
      await deleteUserFn({ uid: profileId })
      delOpen = false
      await Swal.fire({ title: 'User deleted', icon: 'success', timer: 1200, showConfirmButton: false })
      goto('/users')
    } catch (err) {
      delError = err.message
    }
    deleting = false
  }

  const fmtExpiry = m => m?.expiresAt?.toDate().toLocaleDateString('en-AU', { day: 'numeric', month: 'short', year: 'numeric' })
  const toInput = d => `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`

  onMount(async () => {
    if (!canEdit) { goto('/home'); return }
    try {
      const [snap, memberSnap] = await Promise.all([
        getDoc(doc(db, 'user', profileId)),
        getDoc(doc(db, 'membership', profileId)),
      ])
      if (!snap.exists()) {
        await Swal.fire('Profile not found', '', 'error')
        goto(isSelf ? '/home' : '/users')
        return
      }
      const d = snap.data()
      name        = d.name ?? ''
      email       = d.email ?? ''
      email2      = d.email2 ?? ''
      phone       = d.phone ?? ''
      // 'profile' was renamed 'users': show it as Users, so an admin's next save converts it
      permissions = [...new Set((Array.isArray(d.permissions) ? d.permissions : []).map(p => p === 'profile' ? 'users' : p))]
      if (memberSnap.exists()) {
        membership = memberSnap.data()
        const exp  = membership.expiresAt?.toDate()
        if (exp) memberExpiry = toInput(exp)
      }
      loading     = false
    } catch (err) {
      await Swal.fire('Could not load profile', $online ? err.message : 'You are offline.', 'error')
      goto(isSelf ? '/home' : '/users')
    }
  })

  function togglePermission(key) {
    permissions = permissions.includes(key) ? permissions.filter(p => p !== key) : [...permissions, key]
  }

  async function saveMembership() {
    if (!memberExpiry) return
    if (!$online) { Swal.fire('You are offline', 'Reconnect and try again.', 'warning'); return }
    savingMember = true
    try {
      const data = { expiresAt: Timestamp.fromDate(dateInputToDate(memberExpiry)), updatedAt: serverTimestamp() }
      await setDoc(doc(db, 'membership', profileId), data)
      membership = { expiresAt: data.expiresAt }
      Swal.fire({ title: 'Membership saved', icon: 'success', timer: 1200, showConfirmButton: false })
    } catch (err) {
      Swal.fire('Could not save membership', err.message, 'error')
    }
    savingMember = false
  }

  async function removeMembership() {
    const { isConfirmed } = await Swal.fire({
      title: 'Remove membership?',
      text: 'This deletes the membership record. To record that it lapsed, set an earlier expiry date instead.',
      confirmButtonText: 'Remove',
      confirmButtonColor: '#ef4444',
      showCancelButton: true,
    })
    if (!isConfirmed) return
    if (!$online) { Swal.fire('You are offline', 'Reconnect and try again.', 'warning'); return }
    try {
      await deleteDoc(doc(db, 'membership', profileId))
      membership   = null
      memberExpiry = defaultMembershipExpiry()
    } catch (err) {
      Swal.fire('Could not remove membership', err.message, 'error')
    }
  }

  async function save() {
    if (!name.trim()) { Swal.fire('Name is required', '', 'warning'); return }
    if (!$online) { Swal.fire('You are offline', 'Reconnect and try again.', 'warning'); return }

    const data = { name: name.trim(), phone: phone.trim(), email2: email2.trim() }
    if (canGrant) data.permissions = permissions

    saving = true
    try {
      await updateDoc(doc(db, 'user', profileId), data)
      name = data.name; phone = data.phone; email2 = data.email2
      // Keep the signed-in user's own profile (home greeting, tiles) in step with the edit
      if (isSelf) useProfile({ ...$userProfile, ...data })
      Swal.fire({ title: 'Saved', icon: 'success', timer: 1200, showConfirmButton: false })
    } catch (err) {
      Swal.fire('Could not save', err.code === 'permission-denied' ? 'You do not have permission to make this change.' : err.message, 'error')
    }
    saving = false
  }
</script>

<div class="w-screen min-h-screen bg-gray-100 p-4 md:px-16 md:py-8">
  <button onclick={() => goto(isSelf ? '/home' : '/users')} title={isSelf ? 'Home' : 'Back to users'}>
    <AIcon path={isSelf ? mdiHome : mdiArrowLeft} size="36px" class="text-gray-500"></AIcon>
  </button>
  <div class="text-2xl font-bold my-2">{isSelf ? 'My Profile' : 'Profile'}</div>

  {#if loading}
    <div class="text-gray-400 my-4">Loading…</div>
  {:else}
    <div class="max-w-xl">
      <label class="block my-3">
        <div class="text-sm text-gray-600 mb-1">Name</div>
        <input class="w-full px-2 py-1.5 rounded border disabled:bg-gray-50" bind:value={name} maxlength="80" disabled={!canEdit}>
      </label>
      <label class="block my-3">
        <div class="text-sm text-gray-600 mb-1">Email (Google account)</div>
        <input class="w-full px-2 py-1.5 rounded border bg-gray-50 text-gray-500" value={email} disabled>
      </label>
      <label class="block my-3">
        <div class="text-sm text-gray-600 mb-1">Second email</div>
        <input class="w-full px-2 py-1.5 rounded border disabled:bg-gray-50" type="email" bind:value={email2} maxlength="120" disabled={!canEdit}>
      </label>
      <label class="block my-3">
        <div class="text-sm text-gray-600 mb-1">Phone</div>
        <input class="w-full px-2 py-1.5 rounded border disabled:bg-gray-50" type="tel" bind:value={phone} maxlength="30" disabled={!canEdit}>
      </label>

      {#if canGrant}
        <div class="border-t pt-4 mt-5">
          <div class="font-bold text-gray-700 mb-2">Permissions</div>
          {#each PERMISSIONS as p}
            <!-- An admin can't remove their own Admin: that could leave the club with nobody able to grant it back -->
            {@const locked = isSelf && p.key === 'admin'}
            <label class="flex items-start gap-3 my-2 {locked ? 'opacity-60' : 'cursor-pointer'}">
              <input
                type="checkbox" class="mt-1 w-4 h-4"
                checked={permissions.includes(p.key)}
                disabled={locked}
                onchange={() => togglePermission(p.key)}
              >
              <div>
                <div class="font-medium">{p.label}</div>
                <div class="text-xs text-gray-500">{p.desc}{locked ? ' — ask another admin to remove yours' : ''}</div>
              </div>
            </label>
          {/each}
          <div class="text-xs text-gray-400 mt-2">Changes take effect the next time that person opens or reloads the app.</div>
        </div>
      {/if}

      {#if canEdit}
        <button
          class="bg-blue-500 font-bold hover:shadow rounded px-4 py-1.5 text-white my-5 disabled:opacity-50"
          onclick={save} disabled={saving}
        >{saving ? 'Saving…' : canGrant ? 'Save details & permissions' : 'Save details'}</button>
      {/if}

      <div class="border-t pt-4 mb-5">
        <div class="font-bold text-gray-700 mb-2">Membership</div>
        {#if canEditMembership}
          <div class="flex items-center gap-3 flex-wrap">
            <label class="text-sm text-gray-600" for="member-expiry">Expires</label>
            <input id="member-expiry" type="date" bind:value={memberExpiry} class="border rounded px-2 py-1.5 text-sm">
            <button
              class="bg-green-500 text-white font-bold px-3 py-1.5 rounded text-sm disabled:opacity-50"
              onclick={saveMembership} disabled={!memberExpiry || savingMember}
            >{savingMember ? 'Saving…' : 'Save membership'}</button>
            {#if membership}
              <button class="text-red-400 text-sm hover:underline" onclick={removeMembership}>Remove</button>
            {/if}
          </div>
          {#if membership}
            <p class="text-xs mt-1 {isMemberOn(membership) ? 'text-green-600' : 'text-red-400'}">
              {isMemberOn(membership) ? 'Active' : 'Expired'} — expires {fmtExpiry(membership)}
            </p>
          {:else}
            <p class="text-xs text-gray-400 mt-1">No membership on record.</p>
          {/if}
        {:else}
          <span class="inline-block px-3 py-1 rounded text-sm font-semibold {isMemberOn(membership) ? 'bg-green-100 text-green-700' : 'bg-gray-200 text-gray-500'}">
            {#if isMemberOn(membership)}
              Active — expires {fmtExpiry(membership)}
            {:else if membership}
              Expired {fmtExpiry(membership)}
            {:else}
              Not a member
            {/if}
          </span>
        {/if}
      </div>

      {#if canDelete}
        <div class="border-t pt-4 mb-5">
          <button class="border border-red-300 text-red-500 font-semibold px-3 py-1.5 rounded text-sm hover:bg-red-50" onclick={openDelete}>
            Delete user…
          </button>
          <div class="text-xs text-gray-400 mt-1">For an account someone signed in with by mistake.</div>
        </div>
      {/if}

      <div class="text-gray-400 font-mono text-xs break-all">ID: {profileId}</div>
    </div>
  {/if}
</div>

<svelte:window onkeydown={e => { if (e.key === 'Escape' && delOpen && !deleting) delOpen = false }} />

{#if delOpen}
  <!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions -->
  <div class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4" onclick={e => { if (e.target === e.currentTarget && !deleting) delOpen = false }}>
    <div class="bg-white rounded shadow-lg w-full max-w-md flex flex-col" style="max-height:90vh" role="dialog" aria-modal="true" aria-labelledby="del-title">
      <div class="p-4 border-b flex items-center gap-3">
        <div id="del-title" class="font-bold text-xl grow">Delete this user?</div>
        <button class="text-gray-500" onclick={() => delOpen = false} disabled={deleting} title="Close" aria-label="Close"><AIcon path={mdiClose} /></button>
      </div>
      <div class="p-4 overflow-y-auto text-sm">
        <p class="text-gray-600 mb-3">Check this is the right account. This can't be undone.</p>
        <dl class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-1.5">
          <dt class="text-gray-500">Name</dt><dd class="font-semibold break-words">{name || '—'}</dd>
          <dt class="text-gray-500">Email</dt><dd class="break-all">{email || '—'}</dd>
          <dt class="text-gray-500">Second email</dt><dd class="break-all">{email2 || '—'}</dd>
          <dt class="text-gray-500">Phone</dt><dd>{phone || '—'}</dd>
          <dt class="text-gray-500">Permissions</dt><dd>{permLabels()}</dd>
          <dt class="text-gray-500">Membership</dt><dd>{memberText()}</dd>
          {#if delInfo}
            <dt class="text-gray-500">Check-ins</dt><dd data-testid="del-checkins">{delInfo.checkins}</dd>
            <dt class="text-gray-500">Account created</dt><dd>{fmtWhen(delInfo.created)}</dd>
            <dt class="text-gray-500">Last signed in</dt><dd>{fmtWhen(delInfo.lastSignIn)}</dd>
          {:else if !delError}
            <dt class="text-gray-400 col-span-2">Loading account details…</dt>
          {/if}
          <dt class="text-gray-500">User ID</dt><dd class="font-mono text-xs break-all">{profileId}</dd>
        </dl>

        <div class="mt-4 text-gray-600">
          Deleting removes their profile{membership ? ', membership' : ''}{delInfo?.checkins ? `, ${delInfo.checkins} check-in${delInfo.checkins === 1 ? '' : 's'}` : ''} and their sign-in.
          If they sign in with this Google account again, they will start as a new user.
        </div>
        {#if delInfo?.checkins}
          <p class="mt-3 bg-amber-50 border border-amber-200 text-amber-800 rounded px-3 py-2">
            If these check-ins belong to the member's other account, mark them on that account in Sessions before deleting.
          </p>
        {/if}
        {#if delError}<p class="mt-3 text-red-500">{delError}</p>{/if}
      </div>
      <div class="p-4 border-t flex justify-end gap-3">
        <button class="px-4 py-1.5 rounded border font-semibold text-gray-600" onclick={() => delOpen = false} disabled={deleting}>Cancel</button>
        <button
          class="px-4 py-1.5 rounded bg-red-500 text-white font-bold disabled:opacity-50"
          onclick={confirmDelete} disabled={!delInfo || deleting}
        >{deleting ? 'Deleting…' : 'Delete user'}</button>
      </div>
    </div>
  </div>
{/if}
