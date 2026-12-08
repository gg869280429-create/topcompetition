<template>
  <CompetitionPreview v-if="!isAdmin" />
  <div v-else>
    <PageHeader :title="isAdmin ? '新闻管理' : '新闻资讯'">
      <template #actions>
        <el-button v-if="isAdmin" type="primary" @click="openCreate">
          <el-icon>
            <Plus />
          </el-icon>新增新闻
        </el-button>
      </template>
    </PageHeader>

    <el-tabs v-model="panel" @tab-change="changePanel">
      <el-tab-pane label="新闻管理" name="news" />
      <el-tab-pane label="轮播图管理" name="carousel" />
    </el-tabs>
      <div class="search-container">
          <el-select v-if="panel === 'news'" v-model="query.category" placeholder="选择分类" clearable style="width: 130px">
            <el-option v-for="(label, value) in CONTENT_CATEGORY" :key="value" :label="label" :value="value" />
          </el-select>
          <el-select v-if="isAdmin" v-model="query.status" placeholder="选择状态" clearable style="width: 130px">
            <el-option v-for="(label, value) in CONTENT_STATUS" :key="value" :label="label" :value="value" />
          </el-select>
          <el-input v-model="query.keyword" placeholder="请输入标题关键词" clearable style="width: 180px"
            @keyup.enter="handleSearch" />
          <el-button type="primary" @click="handleSearch">查询</el-button>
          <el-button @click="handleReset">重置</el-button>
      </div>

      <ContentNewsTable v-if="panel === 'news'" :list="list" :loading="loading" :is-admin="isAdmin" @view="openDetail"
        @edit="openEdit" @status="changeStatus" @delete="handleDelete" />
      <ContentCarouselTable v-else :list="list" :loading="loading" :cover-urls="coverUrls" @edit="openEdit" />
      <el-pagination v-model:current-page="query.current" v-model:page-size="query.size" :total="total"
        :page-sizes="[10, 20, 50]" layout="total, sizes, prev, pager, next, jumper" @size-change="fetchList"
        @current-change="fetchList" />
      
    <NewsEditorDialog v-model="dialogVisible" :initial-value="editorInitial" @saved="fetchList" />

    <!-- 详情弹窗 -->
    <ContentDetailDialog v-model="detailVisible" :detail="detail" :cover="detailCover" />
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, onUnmounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import PageHeader from '@/components/PageHeader.vue'
import CompetitionPreview from '@/components/CompetitionPreview.vue'
import NewsEditorDialog from '@/components/NewsEditorDialog.vue'
import ContentNewsTable from './components/ContentNewsTable.vue'
import ContentCarouselTable from './components/ContentCarouselTable.vue'
import ContentDetailDialog from './components/ContentDetailDialog.vue'
import { useUserStore } from '@/store/user'
import {
  pageContent,
  getContent,
  deleteContent,
  getContentCover,
  updateContentStatus,
} from '@/api/content'
import { CONTENT_CATEGORY, CONTENT_STATUS } from '@/constants/dict'
import { safeOfficialUrl } from './safeUrl'

const userStore = useUserStore()
const isAdmin = computed(
  () => userStore.role === 'ADMIN' || userStore.role === 'MAJOR_ADMIN'
)

const panel = ref('news')
function changePanel() {
  query.category = panel.value === 'carousel' ? 'NEWS' : ''
  query.current = 1
  fetchList()
}
const loading = ref(false)
const list = ref([])
const total = ref(0)
const query = reactive({
  current: 1,
  size: 10,
  category: '',
  status: '',
  keyword: '',
})

const dialogVisible = ref(false)
const detailVisible = ref(false)
const editorInitial = ref({})
const detail = ref({})
const detailCover = ref('')
const coverUrls = ref({})
let listVersion = 0
function releaseListCovers() {
  Object.values(coverUrls.value).forEach((url) => URL.revokeObjectURL(url))
  coverUrls.value = {}
}

async function fetchList() {
  const version = ++listVersion
  loading.value = true
  try {
    const res = await pageContent(query)
    if (version !== listVersion) return
    list.value = res.data.records
    total.value = res.data.total
    releaseListCovers()
    if (panel.value === 'carousel') {
      const entries = await Promise.all(
        list.value
          .filter((row) => row.coverFileId)
          .map(async (row) => {
            try {
              return [
                row.id,
                URL.createObjectURL(await getContentCover(row.id)),
              ]
            } catch {
              return null
            }
          })
      )
      const covers = Object.fromEntries(entries.filter(Boolean))
      if (version === listVersion) coverUrls.value = covers
      else Object.values(covers).forEach((url) => URL.revokeObjectURL(url))
    }
  } finally {
    if (version === listVersion) loading.value = false
  }
}

function handleSearch() {
  query.current = 1
  fetchList()
}

function handleReset() {
  query.current = 1
  query.category = panel.value === 'carousel' ? 'NEWS' : ''
  query.status = ''
  query.keyword = ''
  fetchList()
}

function openCreate() {
  editorInitial.value = {}
  dialogVisible.value = true
}

async function openEdit(row) {
  editorInitial.value = (await getContent(row.id)).data
  dialogVisible.value = true
}

async function openDetail(row) {
  const res = await getContent(row.id)
  detail.value = res.data
  detailVisible.value = true
  if (detailCover.value) URL.revokeObjectURL(detailCover.value)
  detailCover.value = detail.value.coverFileId
    ? URL.createObjectURL(await getContentCover(detail.value.id))
    : ''
  fetchList()
}

function handleDelete(row) {
  ElMessageBox.confirm(`确定删除内容「${row.title}」吗？`, '提示', {
    type: 'warning',
  })
    .then(async () => {
      await deleteContent(row.id)
      ElMessage.success('删除成功')
      fetchList()
    })
    .catch(() => { })
}

function changeStatus(row, status) {
  if (
    status === 'PUBLISHED' &&
    row.category === 'NEWS' &&
    !safeOfficialUrl(row.officialUrl)
  ) {
    ElMessage.warning('请先编辑补录有效的比赛官网地址')
    return
  }
  const action = status === 'PUBLISHED' ? '发布' : '下线'
  ElMessageBox.confirm(`确定${action}内容「${row.title}」吗？`, '提示', {
    type: 'warning',
  })
    .then(async () => {
      await updateContentStatus(row.id, status)
      ElMessage.success(
        status === 'PUBLISHED' &&
          row.publishStartTime &&
          new Date(row.publishStartTime.replace(' ', 'T')) > new Date()
          ? '已设置定时发布'
          : `${action}成功`
      )
      fetchList()
    })
    .catch(() => { })
}

onUnmounted(() => {
  listVersion++
  releaseListCovers()
  if (detailCover.value) URL.revokeObjectURL(detailCover.value)
})
onMounted(() => {
  if (isAdmin.value) fetchList()
})
</script>
