<template>
  <PageHeader
    :title="isManager ? '成果申报与审核' : '我的获奖记录'"
  ></PageHeader>
  <div class="search-container">
    <el-select v-model="query.status" clearable>
      <el-option v-for="(v, k) in statuses" :key="k" :label="v" :value="k" />
    </el-select>
    <el-button @click="search">查询</el-button>
    <el-button v-if="canWrite" type="primary" @click="create" icon="plus"
      >新增成果申报</el-button
    >
  </div>
  <el-table :data="rows" v-loading="loading" border>
    <el-table-column
      prop="competitionTitle"
      label="竞赛"
      min-width="160"
    /><el-table-column prop="achievementName" label="成果名称" min-width="160"
      ><template #default="{ row }">{{
        row.achievementName || '历史成果，待补录'
      }}</template></el-table-column
    ><el-table-column
      prop="teamName"
      label="团队"
      min-width="140"
    /><el-table-column label="奖项"
      ><template #default="{ row }">{{
        levels[row.awardLevel] || row.awardLevel
      }}</template></el-table-column
    ><el-table-column label="状态"
      ><template #default="{ row }">{{
        statuses[row.status] || row.status
      }}</template></el-table-column
    ><el-table-column
      prop="awardTime"
      label="获奖时间"
      width="170"
    /><el-table-column label="操作" min-width="330"
      ><template #default="{ row }"
        ><el-button link @click="inspect(row.id)">详情与材料</el-button
        ><el-button
          v-if="canEdit(row) && ['DRAFT', 'REJECTED'].includes(row.status)"
          link
          type="primary"
          @click="edit(row)"
          >编辑重提</el-button
        ><el-button
          v-if="canEdit(row) && row.status === 'DRAFT'"
          link
          @click="submit(row)"
          >提交审核</el-button
        ><el-button
          v-if="canEdit(row) && row.status === 'APPROVED'"
          link
          @click="edit(row, true)"
          >更正重审</el-button
        ><template v-if="isManager && row.status === 'PENDING'"
          ><el-button link type="success" @click="review(row, 'APPROVED')"
            >通过</el-button
          ><el-button link type="danger" @click="review(row, 'REJECTED')"
            >驳回</el-button
          ></template
        ><el-button
          v-if="isManager && !['REVOKED', 'CANCELLED'].includes(row.status)"
          link
          type="danger"
          @click="revoke(row)"
          >撤销</el-button
        ></template
      ></el-table-column
    ></el-table
  >
  <el-pagination
    v-model:current-page="query.current"
    :total="total"
    :page-size="query.size"
    layout="total,prev,pager,next"
    @current-change="load"
  />
  <AwardFormDialog ref="formDialogRef" @saved="load" />
  <AwardDetailDialog ref="detailDialogRef" />
</template>
<script setup>
import { ref, reactive, computed, onMounted, watch } from 'vue'
import { useRoute } from 'vue-router'
import { ElMessage, ElMessageBox } from 'element-plus'
import PageHeader from '@/components/PageHeader.vue'
import request from '@/api/request'
import { useUserStore } from '@/store/user'
import { AWARD_LEVEL as levels } from '@/constants/dict'
import AwardFormDialog from './components/AwardFormDialog.vue'
import AwardDetailDialog from './components/AwardDetailDialog.vue'
const store = useUserStore(),
  route = useRoute(),
  isManager = computed(() => ['ADMIN', 'MAJOR_ADMIN'].includes(store.role)),
  canWrite = computed(() => isManager.value || store.role === 'TEACHER')
const statuses = {
  DRAFT: '草稿',
  PENDING: '待审核',
  REJECTED: '已驳回',
  APPROVED: '已通过',
  REVOKED: '已撤销',
  CANCELLED: '竞赛取消',
}
const rows = ref([]),
  total = ref(0),
  loading = ref(false),
  formDialogRef = ref(),
  detailDialogRef = ref()
const query = reactive({ current: 1, size: 10, status: null })
function canEdit(row) {
  return (
    isManager.value ||
    (store.role === 'TEACHER' && row.registrantId === store.userInfo?.id)
  )
}
function search() {
  query.current = 1
  load()
}
async function load() {
  loading.value = true
  try {
    const r = await request.get('/award/page', { params: query })
    rows.value = r.data.records
    total.value = r.data.total
  } finally {
    loading.value = false
  }
}
function create() {
  formDialogRef.value?.openCreate()
}
function edit(row, correction = false) {
  formDialogRef.value?.openEdit(row, correction)
}
async function submit(row) {
  await request.post(`/award/${row.id}/submit`)
  await load()
}
async function review(row, result) {
  try {
    let comment = ''
    if (result === 'REJECTED')
      comment = (
        await ElMessageBox.prompt('请填写驳回原因', '驳回成果', {
          inputValidator: (v) =>
            (!!v?.trim() && v.length <= 255) || '请填写不超过255字的原因',
        })
      ).value
    else
      await ElMessageBox.confirm(
        '确认已核对全部人员及证明材料并通过审核？',
        '成果审核'
      )
    await request.put(`/award/${row.id}/review`, { result, comment })
    await load()
  } catch (e) {
    if (e !== 'cancel' && e !== 'close') throw e
  }
}
async function revoke(row) {
  try {
    const r = await ElMessageBox.prompt(
      '撤销后不计入统计，请填写原因',
      '撤销成果',
      {
        inputValidator: (v) =>
          (!!v?.trim() && v.length <= 1000) || '请填写原因',
      }
    )
    await request.put(`/award/${row.id}/revoke`, { reason: r.value })
    await load()
  } catch (e) {
    if (e !== 'cancel' && e !== 'close') throw e
  }
}
function inspect(id) {
  detailDialogRef.value?.inspect(id)
}
onMounted(async () => {
  await load()
  if (route.query.detail) inspect(route.query.detail)
})
watch(
  () => [route.query.detail, route.query.open],
  () => {
    if (route.query.detail) inspect(route.query.detail)
  }
)
</script>
<style scoped>
.el-pagination {
  margin-top: 18px;
}
</style>
