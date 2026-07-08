<script setup>
import { ref, onMounted, watch, computed } from 'vue'
import { useTransactionsStore } from '../../store/transactions'
import { useProductsStore } from '../../store/products'
import { useUsersStore } from '../../store/users'
import { useToast } from '../../composables/useToast'
import { getAssetUrl, formatDateTime } from '../../utils/helpers'
import Pagination from '../../components/Pagination.vue'
import LoadingState from '../../components/LoadingState.vue'
import EmptyState from '../../components/EmptyState.vue'
import ExportModal from '../../components/ExportModal.vue'
import { 
  Search, 
  History, 
  FileText, 
  Calendar, 
  Upload, 
  Loader2,
  ChevronDown,
  ChevronUp
} from '@lucide/vue'

const props = defineProps({
  activeTab: {
    type: String,
    required: true
  }
})

const { addToast } = useToast()
const transactionsStore = useTransactionsStore()
const productsStore = useProductsStore()
const usersStore = useUsersStore()

const productsList = ref([])
const usersList = ref([])

// Query / Filter states
const search = ref('')
const rowPerPage = ref(10)
const currentPage = ref(1)
const filterType = ref('')
const startDate = ref('')
const endDate = ref('')
const sortBy = ref('created_at')
const sortOrder = ref('desc')
const selectedFilterProduct = ref('')
const selectedFilterUser = ref('')

// Export Modal States
const isExportModalOpen = ref(false)
const exportModule = ref('stockin')
const allowModuleSelection = ref(false)

// Expandable rows state
const expandedRows = ref({})
const toggleRow = (id) => {
  expandedRows.value[id] = !expandedRows.value[id]
}

const transactionColumns = [
  { label: 'Transaction Code', value: 'trx_code' },
  { label: 'Type', value: 'type' },
  { label: 'Product Name', value: 'product_name' },
  { label: 'Quantity', value: 'qty' },
  { label: 'Stock Before', value: 'stock_before' },
  { label: 'Stock After', value: 'stock_after' },
  { label: 'Transaction Date', value: 'transaction_date' },
  { label: 'Actor', value: 'created_by' },
  { label: 'Remarks', value: 'remarks' }
]

const transactionFilters = computed(() => {
  let typeParam = filterType.value || undefined
  if (props.activeTab === 'stock-in') typeParam = 'IN'
  if (props.activeTab === 'stock-out') typeParam = 'OUT'
  if (props.activeTab === 'adjust') typeParam = 'ADJUSTMENT'

  return {
    search: search.value || undefined,
    type: typeParam,
    start_date: startDate.value || undefined,
    end_date: endDate.value || undefined,
    sort_by: sortBy.value || undefined,
    sort_order: sortOrder.value || undefined,
    product_id: selectedFilterProduct.value || undefined,
    created_by: selectedFilterUser.value || undefined
  }
})

const openExport = () => {
  if (props.activeTab === 'history') {
    exportModule.value = 'stockmovements'
    allowModuleSelection.value = false
  } else if (props.activeTab === 'stock-in') {
    exportModule.value = 'stockin'
    allowModuleSelection.value = false
  } else if (props.activeTab === 'stock-out') {
    exportModule.value = 'stockout'
    allowModuleSelection.value = false
  } else if (props.activeTab === 'adjust') {
    exportModule.value = 'adjustment'
    allowModuleSelection.value = false
  }
  
  isExportModalOpen.value = true
}

const fetchProductsList = async () => {
  try {
    const res = await productsStore.fetchAll()
    if (res.success) {
      productsList.value = res.data
    }
  } catch (err) {
    console.error('Failed to load products list', err)
  }
}

const fetchUsersList = async () => {
  try {
    const res = await usersStore.fetchAll()
    if (res.success) {
      usersList.value = res.data
    }
  } catch (err) {
    console.error('Failed to load users list', err)
  }
}

const loadTransactions = async () => {
  try {
    let typeParam = filterType.value || undefined
    if (props.activeTab === 'stock-in') typeParam = 'IN'
    if (props.activeTab === 'stock-out') typeParam = 'OUT'
    if (props.activeTab === 'adjust') typeParam = 'ADJUSTMENT'

    const queryParams = {
      search: search.value,
      row_per_page: rowPerPage.value,
      page: currentPage.value,
      type: typeParam,
      start_date: startDate.value || undefined,
      end_date: endDate.value || undefined,
      sort_by: sortBy.value,
      sort_order: sortOrder.value,
      product_id: selectedFilterProduct.value || undefined,
      created_by: selectedFilterUser.value || undefined
    }

    if (props.activeTab === 'history') {
      await transactionsStore.fetchMovementsPaginated(queryParams)
    } else {
      await transactionsStore.fetchPaginated(queryParams)
    }
  } catch (err) {
    addToast('Failed to load transaction logs.', 'error')
  }
}

watch(() => props.activeTab, () => {
  currentPage.value = 1
  expandedRows.value = {}
  selectedFilterProduct.value = ''
  selectedFilterUser.value = ''
  startDate.value = ''
  endDate.value = ''
  search.value = ''
  filterType.value = ''
  loadTransactions()
})

watch([rowPerPage, currentPage, filterType, sortBy, sortOrder, selectedFilterProduct, selectedFilterUser], () => {
  loadTransactions()
})

let searchTimeout
watch([search, startDate, endDate], () => {
  clearTimeout(searchTimeout)
  searchTimeout = setTimeout(() => {
    currentPage.value = 1
    loadTransactions()
  }, 450)
})

onMounted(() => {
  fetchProductsList()
  fetchUsersList()
  loadTransactions()
})

// Expose loadTransactions for parent component triggers
defineExpose({
  loadTransactions
})
</script>

<template>
  <div class="bg-white border border-slate-200 rounded-2xl shadow-xs overflow-hidden">
    
    <!-- Filters header -->
    <div class="p-5 border-b border-slate-100 bg-slate-50/50 space-y-4 text-left">
      <!-- Row 1: Search and Main Selects -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-3">
        <!-- Search Box -->
        <div class="relative w-full">
          <span class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none text-slate-400">
            <Search class="w-4 h-4" />
          </span>
          <input
            v-model="search"
            type="text"
            placeholder="Search code, product, doc..."
            class="block w-full pl-9 pr-3 py-2 bg-white border border-slate-200 rounded-xl text-slate-800 placeholder-slate-400 text-xs focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-all"
          />
        </div>

        <!-- Type Selector -->
        <div v-if="activeTab === 'history'" class="relative w-full">
          <select 
            v-model="filterType"
            class="block w-full px-3 py-2 bg-white border border-slate-200 rounded-xl text-slate-800 text-xs focus:outline-none focus:border-blue-500 cursor-pointer"
          >
            <option value="">All Types (In/Out/Adjust)</option>
            <option value="IN">Stock In</option>
            <option value="OUT">Stock Out</option>
            <option value="ADJUSTMENT">Adjustment</option>
          </select>
        </div>
        <!-- Empty placeholder if activeTab !== 'history' to align grid -->
        <div v-else class="hidden lg:block"></div>

        <!-- Product Filter -->
        <div v-if="activeTab === 'history'" class="relative w-full">
          <select 
            v-model="selectedFilterProduct"
            class="block w-full px-3 py-2 bg-white border border-slate-200 rounded-xl text-slate-800 text-xs focus:outline-none focus:border-blue-500 cursor-pointer"
          >
            <option value="">All Products</option>
            <option v-for="p in productsList" :key="p.id" :value="p.id">
              {{ p.product_name }}
            </option>
          </select>
        </div>
        <!-- Empty placeholder if activeTab !== 'history' to align grid -->
        <div v-else class="hidden lg:block"></div>

        <!-- Creator Filter -->
        <div class="relative w-full">
          <select 
            v-model="selectedFilterUser"
            class="block w-full px-3 py-2 bg-white border border-slate-200 rounded-xl text-slate-800 text-xs focus:outline-none focus:border-blue-500 cursor-pointer"
          >
            <option value="">All Users</option>
            <option v-for="u in usersList" :key="u.id" :value="u.uuid || u.id">
              {{ u.name }}
            </option>
          </select>
        </div>
      </div>

      <!-- Row 2: Date Range, Page Limit, and Export Button -->
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 pt-1">
        <!-- Date range pickers -->
        <div class="flex items-center gap-2 text-xs font-semibold text-slate-600">
          <Calendar class="w-4 h-4 text-slate-400 shrink-0" />
          <input 
            v-model="startDate"
            type="date"
            class="bg-white border border-slate-200 rounded-xl py-1.5 px-3 text-xs focus:outline-none focus:border-blue-500"
          />
          <span class="text-slate-400 font-medium">to</span>
          <input 
            v-model="endDate"
            type="date"
            class="bg-white border border-slate-200 rounded-xl py-1.5 px-3 text-xs focus:outline-none focus:border-blue-500"
          />
        </div>

        <!-- Show rows and Export Button -->
        <div class="flex flex-wrap items-center gap-4 text-xs font-semibold text-slate-600 self-end sm:self-auto">
          <div class="flex items-center gap-2">
            <span>Show</span>
            <select 
              v-model="rowPerPage"
              class="bg-white border border-slate-200 rounded-xl py-1.5 px-3 focus:outline-none focus:border-blue-500 cursor-pointer"
            >
              <option :value="5">5 rows</option>
              <option :value="10">10 rows</option>
              <option :value="20">20 rows</option>
            </select>
          </div>

          <button
            v-if="activeTab === 'history'"
            @click="openExport"
            class="inline-flex items-center gap-1.5 px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-xl text-xs font-bold transition-colors cursor-pointer shadow-md shadow-emerald-500/10"
          >
            <Upload class="w-4 h-4" />
            <span>Export Excel</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Table Loading state -->
    <LoadingState 
      v-if="transactionsStore.isLoading.value" 
      message="Fetching transaction history..."
    />

    <!-- Empty State -->
    <EmptyState 
      v-else-if="transactionsStore.transactions.value.length === 0"
      title="No Transaction Logs"
      description="No stock movements found matching your current query filters."
      :icon="History"
    />

    <!-- Table View -->
    <div v-else class="overflow-x-auto text-left">
      <table class="w-full text-left border-collapse text-xs text-slate-650">
        <thead>
          <tr class="bg-slate-50 text-slate-400 uppercase font-bold border-b border-slate-150">
            <th v-if="activeTab !== 'history'" class="w-10 px-4 py-3.5"></th>
            <th class="px-6 py-3.5 tracking-wider">Trx Code</th>
            <th class="px-6 py-3.5 tracking-wider">Product Info</th>
            <th class="px-6 py-3.5 tracking-wider">Type</th>
            <th class="px-6 py-3.5 tracking-wider text-right">Quantity</th>
            <th class="px-6 py-3.5 tracking-wider text-right">Before</th>
            <th class="px-6 py-3.5 tracking-wider text-right">After</th>
            <th class="px-6 py-3.5 tracking-wider">Document</th>
            <th class="px-6 py-3.5 tracking-wider">Actor</th>
            <th class="px-6 py-3.5 tracking-wider">Date</th>
            <th class="px-6 py-3.5 tracking-wider">Remarks</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-slate-100">
          <template v-for="tx in transactionsStore.transactions.value" :key="tx.id">
            <tr class="hover:bg-slate-50/50 transition-colors">
              <td v-if="activeTab !== 'history'" class="px-4 py-4 text-center">
                <button 
                  @click="toggleRow(tx.id)"
                  class="p-1 hover:bg-slate-100 rounded-lg transition-colors cursor-pointer text-slate-500 hover:text-slate-800 flex items-center justify-center mx-auto"
                >
                  <component :is="expandedRows[tx.id] ? ChevronUp : ChevronDown" class="w-4.5 h-4.5" />
                </button>
              </td>
              <td class="px-6 py-4 font-mono font-bold text-slate-800">{{ tx.trx_code }}</td>
              <td class="px-6 py-4">
                <div>
                  <p class="font-bold text-slate-900 truncate max-w-[180px] flex items-center gap-1.5">
                    <span>{{ tx.product_name || '-' }}</span>
                    <span 
                      v-if="activeTab !== 'history' && tx.details && tx.details.length > 1"
                      class="px-1.5 py-0.5 text-[9px] font-extrabold bg-blue-50 text-blue-600 rounded border border-blue-100/50 shrink-0"
                    >
                      +{{ tx.details.length - 1 }} more
                    </span>
                  </p>
                  <p class="text-[10px] text-slate-400 mt-0.5">{{ tx.category_name || '-' }}</p>
                </div>
              </td>
              <td class="px-6 py-4">
                <span :class="[
                  'px-2.5 py-0.5 rounded text-[10px] font-bold border',
                  tx.type === 'IN' ? 'bg-emerald-50 text-emerald-700 border-emerald-250/20' : '',
                  tx.type === 'OUT' ? 'bg-rose-50 text-rose-700 border-rose-250/20' : '',
                  tx.type === 'ADJUSTMENT' ? 'bg-amber-50 text-amber-700 border-amber-250/20' : ''
                ]">
                  {{ tx.type }}
                </span>
              </td>
              <td class="px-6 py-4 text-right font-black text-slate-800">{{ tx.qty }}</td>
              <td class="px-6 py-4 text-right text-slate-400 font-mono">{{ tx.stock_before !== null && tx.stock_before !== undefined ? tx.stock_before : '-' }}</td>
              <td class="px-6 py-4 text-right text-slate-800 font-mono font-semibold">{{ tx.stock_after !== null && tx.stock_after !== undefined ? tx.stock_after : '-' }}</td>
              <td class="px-6 py-4">
                <a 
                  v-if="tx.reference_document" 
                  :href="getAssetUrl(tx.reference_document)" 
                  target="_blank"
                  class="inline-flex items-center gap-1 text-[10px] text-blue-600 hover:text-blue-500 font-bold uppercase"
                >
                  <FileText class="w-3.5 h-3.5" />
                  <span>View PDF</span>
                </a>
                <span v-else class="text-slate-400">-</span>
              </td>
              <td class="px-6 py-4 text-slate-700 font-medium">
                {{ tx.creator?.name || tx.creator_name || '-' }}
              </td>
              <td class="px-6 py-4 text-slate-500 whitespace-nowrap">{{ formatDateTime(tx.transaction_date) }}</td>
              <td class="px-6 py-4 text-slate-400 max-w-[150px] truncate" :title="tx.remarks">{{ tx.remarks || '-' }}</td>
            </tr>

            <!-- Expanded Sub-Table -->
            <tr v-if="activeTab !== 'history' && expandedRows[tx.id]">
              <td colspan="11" class="bg-slate-50/40 p-4 border-b border-slate-100">
                <div class="rounded-xl border border-slate-200 bg-white overflow-hidden shadow-xs">
                  <div class="px-4 py-2 bg-slate-50/80 border-b border-slate-200 text-[10.5px] font-bold text-slate-750 flex justify-between items-center">
                    <span>Products in Transaction {{ tx.trx_code }}</span>
                    <span class="text-slate-400 font-mono text-[9.5px]">{{ tx.details.length }} item(s)</span>
                  </div>
                  <table class="w-full text-left text-xs border-collapse">
                    <thead>
                      <tr class="bg-slate-50/30 text-slate-400 uppercase font-bold border-b border-slate-150 text-[9.5px]">
                        <th class="px-4 py-2">Code</th>
                        <th class="px-4 py-2">Product Name</th>
                        <th class="px-4 py-2">Category</th>
                        <th class="px-4 py-2 text-right">Quantity</th>
                        <th class="px-4 py-2 text-right">Stock Before</th>
                        <th class="px-4 py-2 text-right">Stock After</th>
                      </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-100">
                      <tr v-for="det in tx.details" :key="det.id" class="hover:bg-slate-50/20">
                        <td class="px-4 py-2.5 font-mono font-bold text-slate-700">{{ det.product_code }}</td>
                        <td class="px-4 py-2.5 text-slate-800 font-semibold">{{ det.product_name }}</td>
                        <td class="px-4 py-2.5 text-slate-500">{{ det.category_name }}</td>
                        <td class="px-4 py-2.5 text-right font-extrabold text-slate-850">{{ det.qty }}</td>
                        <td class="px-4 py-2.5 text-right text-slate-400 font-mono">{{ det.stock_before }}</td>
                        <td class="px-4 py-2.5 text-right text-slate-800 font-mono font-semibold">{{ det.stock_after }}</td>
                      </tr>
                    </tbody>
                  </table>
                </div>
              </td>
            </tr>
          </template>
        </tbody>
      </table>
    </div>

    <!-- Pagination Footer -->
    <Pagination 
      v-if="transactionsStore.transactions.value.length > 0"
      :from="transactionsStore.meta.value.from"
      :to="transactionsStore.meta.value.to"
      :total="transactionsStore.meta.value.total"
      v-model:current-page="currentPage"
      :last-page="transactionsStore.meta.value.last_page"
    />

    <!-- Export Modal -->
    <ExportModal
      :is-open="isExportModalOpen"
      :module="exportModule"
      :allow-module-selection="allowModuleSelection"
      title="Export Stock Transactions"
      :columns="transactionColumns"
      :filters="transactionFilters"
      @close="isExportModalOpen = false"
    />
  </div>
</template>
