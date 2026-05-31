<script setup lang="ts">
import type { Reservation, StatusAction } from '~/types'
import { STATUS_MAP } from '~/types'

definePageMeta({ middleware: ['auth', 'admin'], layout: 'default' })

const store        = useReservationStore()
const search       = ref('')
const filterStatus = ref('all')
const statuses     = ['all', 'pending', 'confirmed', 'rejected', 'completed', 'cancelled']

const load = async () => {
  await store.fetchAll({
    status: filterStatus.value === 'all' ? undefined : filterStatus.value,
    search: search.value || undefined,
  })
}

onMounted(load)
watch([filterStatus], load)

let searchTimer: ReturnType<typeof setTimeout>
watch(search, () => {
  clearTimeout(searchTimer)
  searchTimer = setTimeout(load, 400)
})

const handle = async (action: StatusAction, id: string) => {
  try {
    if (action === 'cancel') {
      await store.cancel(id)
    } else {
      await store.updateStatus(id, STATUS_MAP[action])
    }
  } catch (err: any) {
    alert(err.message || 'Action failed.')
  }
}

const formatDate = (d: string) =>
  new Date(d).toLocaleDateString('en-US', {
    month: 'short', day: 'numeric', year: 'numeric'
  })
</script>

<template>
  <div>

    <!-- Header -->
    <div class="res-header">
      <div>
        <h1 style="font-size:24px;font-weight:700;color:#1C1917;font-family:'Playfair Display',serif;margin:0 0 4px;">
          Reservation Management
        </h1>
        <p style="margin:0;color:#78716C;font-size:14px;">
          {{ store.pagination?.total ?? 0 }} total reservations
        </p>
      </div>
    </div>

    <!-- Search bar -->
    <div style="margin-bottom:12px;">
      <input
        v-model="search"
        placeholder="Search by customer name or table..."
        style="width:100%;padding:10px 14px;border:1.5px solid #E5E7EB;border-radius:10px;font-size:14px;font-family:'DM Sans',sans-serif;outline:none;background:#fff;box-sizing:border-box;"
      />
    </div>

    <!-- Status filter pills -->
    <div class="filter-pills">
      <button
        v-for="s in statuses"
        :key="s"
        @click="filterStatus = s"
        :style="filterStatus === s
          ? 'padding:7px 14px;border:1.5px solid #D97706;border-radius:20px;background:#FEF3C7;color:#92400E;font-size:13px;font-weight:600;cursor:pointer;font-family:inherit;text-transform:capitalize;white-space:nowrap;'
          : 'padding:7px 14px;border:1px solid #E5E7EB;border-radius:20px;background:#fff;color:#6B7280;font-size:13px;cursor:pointer;font-family:inherit;text-transform:capitalize;white-space:nowrap;'"
      >
        {{ s }}
      </button>
    </div>

    <!-- Loading skeleton -->
    <div v-if="store.loading" style="display:flex;flex-direction:column;gap:10px;">
      <div v-for="i in 5" :key="i"
        style="height:60px;background:#fff;border-radius:10px;border:1px solid #E5E7EB;">
      </div>
    </div>

    <!-- Empty state -->
    <div v-else-if="store.reservations.length === 0"
      style="text-align:center;padding:48px 24px;background:#fff;border-radius:14px;border:1px solid #E5E7EB;">
      <p style="font-size:32px;margin-bottom:8px;">📭</p>
      <p style="font-weight:600;color:#1C1917;margin-bottom:4px;">No reservations found</p>
      <p style="color:#78716C;font-size:14px;">Try a different filter or search term.</p>
    </div>

    <template v-else>

      <!-- ══════════════════════════════
           DESKTOP TABLE VIEW
      ══════════════════════════════ -->
      <div class="desktop-table-wrap">
        <div style="background:#fff;border:1px solid #E5E7EB;border-radius:14px;overflow:hidden;">
          <table style="width:100%;border-collapse:collapse;min-width:700px;">
            <thead>
              <tr style="background:#FAFAF9;">
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Customer</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Date & Time</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Table</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Type</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Status</th>
                <th style="padding:12px 16px;font-size:12px;font-weight:600;color:#6B7280;text-align:left;border-bottom:1px solid #E5E7EB;">Actions</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="r in store.reservations"
                :key="r.id"
                style="border-bottom:1px solid #F5F5F4;"
              >
                <td style="padding:12px 16px;">
                  <div style="display:flex;align-items:center;gap:8px;">
                    <div style="width:30px;height:30px;background:#FEF3C7;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:700;color:#92400E;flex-shrink:0;">
                      {{ r.user.name.charAt(0) }}
                    </div>
                    <div>
                      <div style="font-size:14px;font-weight:500;color:#1C1917;">{{ r.user.name }}</div>
                      <div style="font-size:12px;color:#9CA3AF;">{{ r.user.email }}</div>
                    </div>
                  </div>
                </td>
                <td style="padding:12px 16px;">
                  <div style="font-size:13px;font-weight:500;color:#374151;">{{ formatDate(r.date) }}</div>
                  <div style="font-size:12px;color:#9CA3AF;">{{ r.time }}</div>
                </td>
                <td style="padding:12px 16px;font-weight:600;color:#1C1917;font-size:13px;">
                  T{{ String(r.table.table_number).padStart(2, '0') }}
                </td>
                <td style="padding:12px 16px;color:#6B7280;font-size:13px;text-transform:capitalize;">
                  {{ r.table.table_type_name }}
                </td>
                <td style="padding:12px 16px;">
                  <StatusBadge :status="r.status" />
                </td>
                <td style="padding:12px 16px;">
                  <div style="display:flex;gap:6px;flex-wrap:wrap;">
                    <template v-if="r.status === 'pending'">
                      <button @click="handle('confirm', r.id)"
                        style="padding:5px 12px;background:#D1FAE5;color:#065F46;border:none;border-radius:7px;font-size:12px;font-weight:600;cursor:pointer;font-family:inherit;">
                        Confirm
                      </button>
                      <button @click="handle('reject', r.id)"
                        style="padding:5px 12px;background:#FEE2E2;color:#991B1B;border:none;border-radius:7px;font-size:12px;font-weight:600;cursor:pointer;font-family:inherit;">
                        Reject
                      </button>
                    </template>
                    <button v-if="r.status === 'confirmed'" @click="handle('complete', r.id)"
                      style="padding:5px 12px;background:#EFF6FF;color:#1E40AF;border:none;border-radius:7px;font-size:12px;font-weight:600;cursor:pointer;font-family:inherit;">
                      Complete
                    </button>
                  </div>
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
          v-for="r in store.reservations"
          :key="r.id"
          style="background:#fff;border:1px solid #E5E7EB;border-radius:14px;padding:16px;"
        >
          <!-- Card top row: avatar + name + badge -->
          <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px;">
            <div style="width:38px;height:38px;background:#FEF3C7;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;color:#92400E;flex-shrink:0;">
              {{ r.user.name.charAt(0) }}
            </div>
            <div style="flex:1;min-width:0;">
              <div style="font-size:14px;font-weight:700;color:#1C1917;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">
                {{ r.user.name }}
              </div>
              <div style="font-size:12px;color:#9CA3AF;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">
                {{ r.user.email }}
              </div>
            </div>
            <StatusBadge :status="r.status" />
          </div>

          <!-- Card detail rows -->
          <div style="background:#FAFAF9;border-radius:10px;padding:10px 12px;margin-bottom:12px;display:flex;flex-direction:column;gap:6px;">
            <div style="display:flex;justify-content:space-between;align-items:center;">
              <span style="font-size:12px;color:#78716C;">Date</span>
              <span style="font-size:13px;font-weight:600;color:#1C1917;">{{ formatDate(r.date) }}</span>
            </div>
            <div style="display:flex;justify-content:space-between;align-items:center;">
              <span style="font-size:12px;color:#78716C;">Time</span>
              <span style="font-size:13px;font-weight:600;color:#1C1917;">{{ r.time }}</span>
            </div>
            <div style="display:flex;justify-content:space-between;align-items:center;">
              <span style="font-size:12px;color:#78716C;">Table</span>
              <span style="font-size:13px;font-weight:600;color:#1C1917;">
                T{{ String(r.table.table_number).padStart(2,'0') }} · {{ r.table.table_type_name }}
              </span>
            </div>
            <div v-if="r.description" style="display:flex;justify-content:space-between;align-items:flex-start;gap:8px;">
              <span style="font-size:12px;color:#78716C;flex-shrink:0;">Notes</span>
              <span style="font-size:12px;color:#78716C;font-style:italic;text-align:right;">
                "{{ r.description }}"
              </span>
            </div>
          </div>

          <!-- Card action buttons -->
          <div v-if="r.status === 'pending' || r.status === 'confirmed'"
            style="display:flex;gap:8px;">
            <template v-if="r.status === 'pending'">
              <button @click="handle('confirm', r.id)"
                style="flex:1;padding:9px;background:#D1FAE5;color:#065F46;border:none;border-radius:9px;font-size:13px;font-weight:600;cursor:pointer;font-family:inherit;">
                ✓ Confirm
              </button>
              <button @click="handle('reject', r.id)"
                style="flex:1;padding:9px;background:#FEE2E2;color:#991B1B;border:none;border-radius:9px;font-size:13px;font-weight:600;cursor:pointer;font-family:inherit;">
                ✕ Reject
              </button>
            </template>
            <button v-if="r.status === 'confirmed'" @click="handle('complete', r.id)"
              style="flex:1;padding:9px;background:#EFF6FF;color:#1E40AF;border:none;border-radius:9px;font-size:13px;font-weight:600;cursor:pointer;font-family:inherit;">
              ✓ Mark Complete
            </button>
          </div>

        </div>
      </div>

      <!-- Pagination -->
      <div
        v-if="store.pagination && store.pagination.totalPages > 1"
        style="display:flex;align-items:center;justify-content:space-between;padding:16px;background:#fff;border:1px solid #E5E7EB;border-radius:14px;margin-top:12px;flex-wrap:wrap;gap:10px;"
      >
        <span style="font-size:13px;color:#78716C;">
          Page {{ store.pagination.page }} of {{ store.pagination.totalPages }}
          · {{ store.pagination.total }} total
        </span>
        <div style="display:flex;gap:8px;">
          <button
            :disabled="!store.pagination.hasPrev"
            @click="store.fetchAll({ page: store.pagination!.page - 1 })"
            style="padding:7px 16px;border:1px solid #E5E7EB;border-radius:9px;background:#fff;font-size:13px;cursor:pointer;font-family:inherit;"
            :style="!store.pagination.hasPrev ? 'opacity:0.4;cursor:not-allowed;' : ''"
          >
            ← Prev
          </button>
          <button
            :disabled="!store.pagination.hasNext"
            @click="store.fetchAll({ page: store.pagination!.page + 1 })"
            style="padding:7px 16px;border:1px solid #E5E7EB;border-radius:9px;background:#fff;font-size:13px;cursor:pointer;font-family:inherit;"
            :style="!store.pagination.hasNext ? 'opacity:0.4;cursor:not-allowed;' : ''"
          >
            Next →
          </button>
        </div>
      </div>

    </template>

  </div>
</template>

<style scoped>
.res-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
  gap: 12px;
  flex-wrap: wrap;
}

.filter-pills {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
  flex-wrap: wrap;
}

/* Desktop: show table, hide cards */
.desktop-table-wrap { display: block; }
.mobile-card-list   { display: none;  }

/* Mobile: hide table, show cards */
@media (max-width: 768px) {
  .desktop-table-wrap { display: none;  }
  .mobile-card-list   {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
}
</style>