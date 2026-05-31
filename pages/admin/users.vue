<script setup lang="ts">
import type { User } from '~/types'

definePageMeta({ middleware: ['auth', 'admin'], layout: 'default' })

const store       = useUsersStore()
const api         = useApi()
const search      = ref('')
const showModal   = ref(false)
const formError   = ref('')
const formLoading = ref(false)

const newUser = reactive({
  name:         '',
  email:        '',
  password:     '',
  phone_number: '',
  role:         'staff' as 'staff' | 'admin'
})

const roleColors: Record<string, string> = {
  admin:    'background:#EDE9FE;color:#5B21B6;',
  staff:    'background:#DCFCE7;color:#166534;',
  customer: 'background:#FEF3C7;color:#92400E;',
}

const roleLabel: Record<string, string> = {
  admin:    'Admin',
  staff:    'Staff',
  customer: 'Customer',
}

onMounted(() => store.fetchAll())

let timer: ReturnType<typeof setTimeout>
watch(search, () => {
  clearTimeout(timer)
  timer = setTimeout(() => store.fetchAll({ search: search.value }), 400)
})

const handleDelete = async (id: string, name: string) => {
  if (!confirm(`Delete user "${name}"? This cannot be undone.`)) return
  try {
    await store.remove(id)
  } catch (err: any) {
    alert(err.message || 'Failed to delete user.')
  }
}

const handleRoleChange = async (id: string, role: string) => {
  try {
    await store.updateRole(id, role)
  } catch (err: any) {
    alert(err.message || 'Failed to update role.')
  }
}

const openModal = () => {
  formError.value        = ''
  newUser.name           = ''
  newUser.email          = ''
  newUser.password       = ''
  newUser.phone_number   = ''
  newUser.role           = 'staff'
  showModal.value        = true
}

const createUser = async () => {
  formError.value = ''
  if (!newUser.name || !newUser.email || !newUser.password) {
    formError.value = 'Name, email and password are required.'
    return
  }
  formLoading.value = true
  try {
    await api.post('/auth/register', {
      name:         newUser.name,
      email:        newUser.email,
      password:     newUser.password,
      phone_number: newUser.phone_number || undefined
    })

    if (newUser.role !== 'customer') {
      const users   = await api.get('/users', { search: newUser.email })
      const created = users.items?.[0]
      if (created) {
        await api.patch(`/users/${created.id}/role`, { role: newUser.role })
      }
    }

    showModal.value = false
    await store.fetchAll()
  } catch (err: any) {
    formError.value = err.message || 'Failed to create user.'
  } finally {
    formLoading.value = false
  }
}
</script>

<template>
  <div>

    <!-- Header -->
    <div class="users-header">
      <div>
        <h1 style="font-size:24px;font-weight:700;color:#1C1917;font-family:'Playfair Display',serif;margin:0 0 4px;">
          User Management
        </h1>
        <p style="margin:0;color:#78716C;font-size:14px;">
          {{ store.pagination?.total ?? 0 }} registered users
        </p>
      </div>
      <button @click="openModal"
        style="display:inline-flex;align-items:center;gap:6px;background:#D97706;color:#fff;padding:10px 18px;border:none;border-radius:9px;font-weight:600;font-size:14px;cursor:pointer;font-family:inherit;white-space:nowrap;flex-shrink:0;">
        + Add Staff / Admin
      </button>
    </div>

    <!-- Search -->
    <div style="margin-bottom:16px;">
      <input
        v-model="search"
        placeholder="Search by name or email..."
        style="width:100%;padding:10px 14px;border:1.5px solid #E5E7EB;border-radius:10px;font-size:14px;font-family:inherit;outline:none;background:#fff;box-sizing:border-box;"
      />
    </div>

    <!-- Loading -->
    <div v-if="store.loading" style="display:flex;flex-direction:column;gap:10px;">
      <div v-for="i in 4" :key="i"
        style="height:64px;background:#fff;border-radius:10px;border:1px solid #E5E7EB;">
      </div>
    </div>

    <!-- Empty -->
    <div v-else-if="store.users.length === 0"
      style="text-align:center;padding:48px 24px;background:#fff;border-radius:14px;border:1px solid #E5E7EB;">
      <p style="font-size:32px;margin-bottom:8px;">👥</p>
      <p style="font-weight:600;color:#1C1917;margin-bottom:4px;">No users found</p>
      <p style="color:#78716C;font-size:14px;">Try a different search term.</p>
    </div>

    <template v-else>

      <!-- ══════════════════════════════
           DESKTOP TABLE VIEW
      ══════════════════════════════ -->
      <div class="desktop-table-wrap">
        <div style="background:#fff;border:1px solid #E5E7EB;border-radius:14px;overflow:hidden;">
          <table style="width:100%;border-collapse:collapse;">
            <thead>
              <tr style="background:#FAFAF9;">
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">User</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Email</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Phone</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Role</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Actions</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="u in store.users"
                :key="u.id"
                style="border-bottom:1px solid #F5F5F4;"
              >
                <td style="padding:12px 16px;">
                  <div style="display:flex;align-items:center;gap:10px;">
                    <div style="width:34px;height:34px;background:#FEF3C7;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:700;color:#92400E;flex-shrink:0;">
                      {{ u.name.charAt(0).toUpperCase() }}
                    </div>
                    <span style="font-size:14px;font-weight:500;color:#1C1917;">{{ u.name }}</span>
                  </div>
                </td>
                <td style="padding:12px 16px;font-size:13px;color:#6B7280;">{{ u.email }}</td>
                <td style="padding:12px 16px;font-size:13px;color:#6B7280;">{{ u.phone_number || '—' }}</td>
                <td style="padding:12px 16px;">
                  <select
                    :value="u.role"
                    @change="handleRoleChange(u.id, ($event.target as HTMLSelectElement).value)"
                    :style="roleColors[u.role] || ''"
                    style="font-size:12px;font-weight:600;padding:4px 10px;border-radius:20px;border:none;cursor:pointer;font-family:inherit;text-transform:capitalize;outline:none;"
                  >
                    <option value="customer">customer</option>
                    <option value="staff">staff</option>
                    <option value="admin">admin</option>
                  </select>
                </td>
                <td style="padding:12px 16px;">
                  <button
                    @click="handleDelete(u.id, u.name)"
                    style="background:#FEE2E2;color:#991B1B;border:none;border-radius:7px;padding:5px 12px;font-size:12px;font-weight:600;cursor:pointer;font-family:inherit;">
                    Delete
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- ══════════════════════════════
           MOBILE CARD VIEW
      ══════════════════════════════ -->
      <div class="mobile-card-list">
        <div
          v-for="u in store.users"
          :key="u.id"
          style="background:#fff;border:1px solid #E5E7EB;border-radius:14px;padding:16px;"
        >
          <!-- Top row: avatar + name + role badge -->
          <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px;">
            <div style="width:42px;height:42px;background:#FEF3C7;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:16px;font-weight:700;color:#92400E;flex-shrink:0;">
              {{ u.name.charAt(0).toUpperCase() }}
            </div>
            <div style="flex:1;min-width:0;">
              <div style="font-size:15px;font-weight:700;color:#1C1917;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">
                {{ u.name }}
              </div>
              <div style="font-size:12px;color:#9CA3AF;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">
                {{ u.email }}
              </div>
            </div>
            <span
              :style="roleColors[u.role] || ''"
              style="font-size:11px;font-weight:600;padding:4px 10px;border-radius:20px;text-transform:capitalize;flex-shrink:0;"
            >
              {{ roleLabel[u.role] ?? u.role }}
            </span>
          </div>

          <!-- Detail rows -->
          <div style="background:#FAFAF9;border-radius:10px;padding:10px 12px;margin-bottom:12px;display:flex;flex-direction:column;gap:6px;">
            <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;">
              <span style="font-size:12px;color:#78716C;flex-shrink:0;">Phone</span>
              <span style="font-size:13px;font-weight:500;color:#1C1917;">
                {{ u.phone_number || '—' }}
              </span>
            </div>
            <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;">
              <span style="font-size:12px;color:#78716C;flex-shrink:0;">Role</span>
              <select
                :value="u.role"
                @change="handleRoleChange(u.id, ($event.target as HTMLSelectElement).value)"
                :style="roleColors[u.role] || ''"
                style="font-size:12px;font-weight:600;padding:4px 10px;border-radius:20px;border:none;cursor:pointer;font-family:inherit;text-transform:capitalize;outline:none;"
              >
                <option value="customer">customer</option>
                <option value="staff">staff</option>
                <option value="admin">admin</option>
              </select>
            </div>
          </div>

          <!-- Delete button -->
          <button
            @click="handleDelete(u.id, u.name)"
            style="width:100%;padding:9px;background:#FEE2E2;color:#991B1B;border:none;border-radius:9px;font-size:13px;font-weight:600;cursor:pointer;font-family:inherit;"
          >
            Delete User
          </button>

        </div>
      </div>

    </template>

    <!-- ══════════════════════════════
         ADD USER MODAL
    ══════════════════════════════ -->
    <div v-if="showModal"
      style="position:fixed;inset:0;background:rgba(0,0,0,0.5);display:flex;align-items:flex-end;justify-content:center;z-index:100;padding:0;"
      class="modal-backdrop"
    >
      <div class="modal-sheet">

        <!-- Modal handle bar (mobile) -->
        <div class="modal-handle"></div>

        <!-- Modal header -->
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;">
          <h2 style="font-family:'Playfair Display',serif;font-size:20px;font-weight:700;color:#1C1917;margin:0;">
            Add Staff / Admin
          </h2>
          <button @click="showModal = false"
            style="background:none;border:none;font-size:24px;cursor:pointer;color:#78716C;line-height:1;padding:4px;">
            ×
          </button>
        </div>

        <!-- Notice -->
        <div style="background:#FEF3C7;border-radius:10px;padding:10px 14px;font-size:13px;color:#92400E;margin-bottom:20px;line-height:1.5;">
          ℹ️ Customers register themselves. This form creates <strong>staff</strong> or <strong>admin</strong> accounts only.
        </div>

        <!-- Form error -->
        <div v-if="formError"
          style="background:#FEE2E2;color:#991B1B;font-size:13px;border-radius:9px;padding:10px 14px;margin-bottom:16px;">
          {{ formError }}
        </div>

        <!-- Name -->
        <div style="margin-bottom:14px;">
          <label style="display:block;font-size:13px;font-weight:600;color:#374151;margin-bottom:6px;">
            Full name <span style="color:#D97706;">*</span>
          </label>
          <input v-model="newUser.name" type="text" placeholder="John Doe"
            style="width:100%;padding:11px 14px;border:1.5px solid #E5E7EB;border-radius:10px;font-size:14px;font-family:inherit;outline:none;background:#FAFAF9;box-sizing:border-box;" />
        </div>

        <!-- Email -->
        <div style="margin-bottom:14px;">
          <label style="display:block;font-size:13px;font-weight:600;color:#374151;margin-bottom:6px;">
            Email <span style="color:#D97706;">*</span>
          </label>
          <input v-model="newUser.email" type="email" placeholder="staff@bookit.com"
            style="width:100%;padding:11px 14px;border:1.5px solid #E5E7EB;border-radius:10px;font-size:14px;font-family:inherit;outline:none;background:#FAFAF9;box-sizing:border-box;" />
        </div>

        <!-- Phone -->
        <div style="margin-bottom:14px;">
          <label style="display:block;font-size:13px;font-weight:600;color:#374151;margin-bottom:6px;">
            Phone number
          </label>
          <input v-model="newUser.phone_number" type="tel" placeholder="+62 812-xxxx-xxxx"
            style="width:100%;padding:11px 14px;border:1.5px solid #E5E7EB;border-radius:10px;font-size:14px;font-family:inherit;outline:none;background:#FAFAF9;box-sizing:border-box;" />
        </div>

        <!-- Password -->
        <div style="margin-bottom:14px;">
          <label style="display:block;font-size:13px;font-weight:600;color:#374151;margin-bottom:6px;">
            Password <span style="color:#D97706;">*</span>
          </label>
          <input v-model="newUser.password" type="password" placeholder="Min. 6 characters"
            style="width:100%;padding:11px 14px;border:1.5px solid #E5E7EB;border-radius:10px;font-size:14px;font-family:inherit;outline:none;background:#FAFAF9;box-sizing:border-box;" />
        </div>

        <!-- Role -->
        <div style="margin-bottom:24px;">
          <label style="display:block;font-size:13px;font-weight:600;color:#374151;margin-bottom:8px;">
            Role <span style="color:#D97706;">*</span>
          </label>
          <div style="display:flex;gap:10px;">
            <label
              :style="newUser.role === 'staff'
                ? 'flex:1;display:flex;align-items:center;gap:8px;padding:12px 14px;border:1.5px solid #D97706;border-radius:10px;background:#FEF3C7;cursor:pointer;'
                : 'flex:1;display:flex;align-items:center;gap:8px;padding:12px 14px;border:1px solid #E5E7EB;border-radius:10px;background:#fff;cursor:pointer;'"
            >
              <input type="radio" value="staff" v-model="newUser.role" style="accent-color:#D97706;" />
              <div>
                <div style="font-size:14px;font-weight:600;color:#1C1917;">Staff</div>
                <div style="font-size:11px;color:#78716C;">View reservations</div>
              </div>
            </label>
            <label
              :style="newUser.role === 'admin'
                ? 'flex:1;display:flex;align-items:center;gap:8px;padding:12px 14px;border:1.5px solid #D97706;border-radius:10px;background:#FEF3C7;cursor:pointer;'
                : 'flex:1;display:flex;align-items:center;gap:8px;padding:12px 14px;border:1px solid #E5E7EB;border-radius:10px;background:#fff;cursor:pointer;'"
            >
              <input type="radio" value="admin" v-model="newUser.role" style="accent-color:#D97706;" />
              <div>
                <div style="font-size:14px;font-weight:600;color:#1C1917;">Admin</div>
                <div style="font-size:11px;color:#78716C;">Full access</div>
              </div>
            </label>
          </div>
        </div>

        <!-- Buttons -->
        <div style="display:flex;gap:10px;">
          <button @click="showModal = false"
            style="flex:1;padding:12px;border:1.5px solid #E5E7EB;border-radius:10px;background:transparent;color:#6B7280;font-size:14px;font-weight:600;cursor:pointer;font-family:inherit;">
            Cancel
          </button>
          <button
            :disabled="formLoading"
            @click="createUser"
            style="flex:2;padding:12px;background:#D97706;color:#fff;border:none;border-radius:10px;font-size:14px;font-weight:600;cursor:pointer;font-family:inherit;"
            :style="formLoading ? 'opacity:0.6;cursor:not-allowed;' : ''"
          >
            {{ formLoading ? 'Creating...' : 'Create Account' }}
          </button>
        </div>

      </div>
    </div>

  </div>
</template>

<style scoped>
.users-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
  gap: 12px;
  flex-wrap: wrap;
}

/* Desktop: show table, hide cards */
.desktop-table-wrap { display: block; }
.mobile-card-list   { display: none;  }

/* Modal: centered on desktop */
.modal-backdrop {
  align-items: center;
  padding: 20px;
}
.modal-sheet {
  background: #fff;
  border-radius: 16px;
  padding: 28px;
  width: 100%;
  max-width: 480px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 8px 40px rgba(0,0,0,0.2);
}
.modal-handle {
  display: none;
}

/* Mobile: show cards, hide table, bottom sheet modal */
@media (max-width: 768px) {
  .desktop-table-wrap { display: none; }
  .mobile-card-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  /* Bottom sheet style on mobile */
  .modal-backdrop {
    align-items: flex-end;
    padding: 0;
  }
  .modal-sheet {
    border-radius: 20px 20px 0 0;
    max-width: 100%;
    max-height: 92vh;
    padding: 16px 20px 32px;
  }
  .modal-handle {
    display: block;
    width: 40px;
    height: 4px;
    background: #E5E7EB;
    border-radius: 2px;
    margin: 0 auto 16px;
  }
}
</style>