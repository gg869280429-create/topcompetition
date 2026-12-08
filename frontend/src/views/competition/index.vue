<template>
  <div>
    <div class="search-container">
      <el-input
        v-model="query.keyword"
        placeholder="请输入竞赛名称"
        clearable
        @clear="handleReset"
        @keyup.enter="handleSearch"
      />
      <el-select
        v-model="query.status"
        placeholder="选择状态"
        clearable
        @clear="handleReset"
      >
        <el-option
          v-for="(label, value) in COMPETITION_STATUS"
          :key="value"
          :label="label"
          :value="value"
        />
      </el-select>
      <el-select
        v-model="query.level"
        placeholder="选择级别"
        clearable
        @clear="handleReset"
      >
        <el-option
          v-for="(label, value) in COMPETITION_LEVEL"
          :key="value"
          :label="label"
          :value="value"
        />
      </el-select>
      <el-select
        v-model="query.competitionType"
        placeholder="选择赛制"
        @clear="handleReset"
        clearable
        style="width: 130px"
      >
        <el-option
          v-for="(label, value) in COMPETITION_TYPE"
          :key="value"
          :label="label"
          :value="value"
        />
      </el-select>
      <el-button type="primary" @click="handleSearch">查询</el-button>
      <el-button v-if="isAdmin" type="primary" @click="openCreate" icon="plus">新增竞赛</el-button>
    </div>

    <CompetitionTable
      :list="list"
      :loading="loading"
      @classify="openClassification"
      @edit="openEdit"
      @publish="openPublish"
      @status="changeStatus"
      @cancel="cancelCompetition"
      @delete="handleDelete"
    />

    <div class="pagination-wrapper">
      <el-pagination
        v-model:current-page="query.current"
        v-model:page-size="query.size"
        :total="total"
        :page-sizes="[10, 20, 50]"
        layout="total, sizes, prev, pager, next, jumper"
        @size-change="fetchList"
        @current-change="fetchList"
      />
    </div>

    <CompetitionClassificationDialog
      v-model="classificationVisible"
      v-model:major="classificationMajor"
      :majors="majors"
      :submitting="submitting"
      @save="saveClassification"
    />
    <!-- 新增 / 编辑弹窗 -->
    <CompetitionFormDialog
      ref="formDialogRef"
      :majors="majors"
      @saved="fetchList"
    />

    <CompetitionPublishDialog
      v-model="publishVisible"
      v-model:sync-news="publishForm.syncNews"
      :competition-title="publishForm.competitionTitle"
      :publishing="publishing"
      @confirm="handlePublish"
    />

    <NewsEditorDialog
      v-model="newsEditorVisible"
      :initial-value="newsInitial"
      :default-carousel-weeks="2"
      lock-category
      :publish-action="publishWithNews"
      @saved="fetchList"
    />

    <!-- 详情弹窗 -->
    <CompetitionDetailDialog v-model="detailVisible" :detail="detail" />
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, watch } from 'vue'
import { useRoute } from 'vue-router'
import { ElMessage, ElMessageBox } from 'element-plus'
import PageHeader from '@/components/PageHeader.vue'
import PageContainer from '@/components/PageContainer.vue'
import NewsEditorDialog from '@/components/NewsEditorDialog.vue'
import CompetitionTable from './components/CompetitionTable.vue'
import CompetitionClassificationDialog from './components/CompetitionClassificationDialog.vue'
import CompetitionDetailDialog from './components/CompetitionDetailDialog.vue'
import CompetitionFormDialog from './components/CompetitionFormDialog.vue'
import CompetitionPublishDialog from './components/CompetitionPublishDialog.vue'
import { listMajors } from '@/api/teacher'
import { useUserStore } from '@/store/user'
import {
  pageCompetition,
  getCompetition,
  deleteCompetition,
  updateCompetitionStatus,
  publishCompetition,
} from '@/api/competition'
import { updateCompetitionMajor } from '@/api/competition'
import {
  COMPETITION_TYPE,
  COMPETITION_LEVEL,
  COMPETITION_STATUS,
} from '@/constants/dict'

const route = useRoute()
const userStore = useUserStore()
const isAdmin = computed(
  () => userStore.role === 'ADMIN' || userStore.role === 'MAJOR_ADMIN'
)

const loading = ref(false)
const submitting = ref(false)
const formDialogRef = ref()
const publishVisible = ref(false)
const publishing = ref(false)
const publishForm = reactive({
  id: null,
  competitionTitle: '',
  syncNews: false,
  content: '',
})
const newsEditorVisible = ref(false),
  newsInitial = ref({})

function openPublish(row) {
  Object.assign(publishForm, {
    id: row.id,
    competitionTitle: row.title,
    syncNews: false,
    content: row.description || '',
  })
  publishVisible.value = true
}

async function handlePublish() {
  if (publishing.value) return
  if (publishForm.syncNews) {
    newsInitial.value = {
      title: publishForm.competitionTitle,
      content: publishForm.content,
      category: 'NEWS',
    }
    publishVisible.value = false
    newsEditorVisible.value = true
    return
  }
  publishing.value = true
  try {
    await publishCompetition(publishForm.id, { syncNews: false })
    ElMessage.success('竞赛已发布')
    publishVisible.value = false
    await fetchList()
  } catch {
    return
  } finally {
    publishing.value = false
  }
}
async function publishWithNews(newsId) {
  await publishCompetition(publishForm.id, { syncNews: true, newsId })
}
const list = ref([])
const majors = ref([])
const classificationVisible = ref(false),
  classification = reactive({ id: null, majorId: null, allMajors: false })
const classificationMajor = computed({
  get: () => (classification.allMajors ? 'ALL' : classification.majorId),
  set: (value) => {
    classification.allMajors = value === 'ALL'
    classification.majorId = value === 'ALL' ? null : value || null
  },
})
function openClassification(row) {
  classification.id = row.id
  classification.majorId = row.majorId
  classification.allMajors = !!row.allMajors
  classificationVisible.value = true
}
async function saveClassification() {
  if (!classification.majorId && !classification.allMajors) {
    ElMessage.warning('请选择专业或全部专业')
    return
  }
  submitting.value = true
  try {
    await updateCompetitionMajor(
      classification.id,
      classification.majorId,
      classification.allMajors
    )
    classificationVisible.value = false
    ElMessage.success('分类已保存')
    await fetchList()
  } finally {
    submitting.value = false
  }
}
const total = ref(0)
const query = reactive({
  current: 1,
  size: 10,
  keyword: '',
  status: '',
  competitionType: '',
  level: '',
})

const detailVisible = ref(false)
const detail = ref({})

async function fetchList() {
  loading.value = true
  try {
    const res = await pageCompetition(query)
    list.value = res.data.records
    total.value = res.data.total
  } finally {
    loading.value = false
  }
}

function handleSearch() {
  query.current = 1
  fetchList()
}

function handleReset() {
  query.current = 1
  query.keyword = ''
  query.status = ''
  query.competitionType = ''
  query.level = ''
  fetchList()
}

function openCreate() {
  formDialogRef.value?.openCreate()
}

function openEdit(row) {
  formDialogRef.value?.openEdit(row)
}

async function openDetail(row) {
  detail.value = (await getCompetition(row.id)).data
  detailVisible.value = true
}

function handleDelete(row) {
  ElMessageBox.confirm(
    `确定删除竞赛「${row.title}」吗？删除后不可恢复。`,
    '提示',
    { type: 'warning' }
  )
    .then(async () => {
      await deleteCompetition(row.id)
      ElMessage.success('删除成功')
      fetchList()
    })
    .catch(() => {})
}

function changeStatus(row, status) {
  const action = { REGISTERING: '发布', IN_PROGRESS: '开始', ENDED: '结束' }[
    status
  ]
  ElMessageBox.confirm(`确定${action}竞赛「${row.title}」吗？`, '提示', {
    type: 'warning',
  })
    .then(async () => {
      await updateCompetitionStatus(row.id, status)
      ElMessage.success(`${action}成功`)
      fetchList()
    })
    .catch(() => {})
}

async function cancelCompetition(row) {
  try {
    const { value } = await ElMessageBox.prompt(
      `请输入取消「${row.title}」的原因，报名记录将保留并通知参赛人员。`,
      '取消竞赛',
      {
        inputValidator: (value) =>
          (!!value?.trim() && value.trim().length <= 1000) ||
          '请填写1至1000字取消原因',
        confirmButtonText: '确认取消竞赛',
      }
    )
    await updateCompetitionStatus(row.id, 'CANCELLED', value.trim())
    ElMessage.success('竞赛已取消')
    fetchList()
  } catch (error) {
    if (error !== 'cancel' && error !== 'close') throw error
  }
}

watch(
  () => [route.query.edit, route.query.open],
  async ([id]) => {
    if (id) openEdit((await getCompetition(Number(id))).data)
  }
)
watch(
  () => [route.query.detail, route.query.open],
  ([id]) => {
    if (id) openDetail({ id: Number(id) })
  }
)
onMounted(async () => {
  majors.value = (await listMajors()).data
  fetchList()
  if (route.query.edit)
    openEdit((await getCompetition(Number(route.query.edit))).data)
  if (route.query.detail) openDetail({ id: Number(route.query.detail) })
})
</script>
