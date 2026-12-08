<template>
  <div>
    <PageHeader :title="isStudent ? '我的报名' : isTeacher ? '指导团队详情' : '报名审核'">
      <template #actions>
      </template>
    </PageHeader>

    <div v-if="isStudent && invitations.length">
      <h3>我的团队邀请</h3>
      <p>首次报名接受邀请后由队长正式提交；已通过报名接受邀请后直接加入。待确认邀请不占用参赛资格。</p>
      <PaginatedList :items="invitations" v-slot="{ items }">
        <el-table :data="items" border>
          <el-table-column prop="registrationId" label="报名编号" />
          <el-table-column prop="competitionTitle" label="竞赛" /><el-table-column prop="teamName" label="团队" /><el-table-column prop="inviterName" label="邀请人" />
          <el-table-column prop="status" label="邀请状态" />
          <el-table-column label="操作">
            <template #default="{ row }">
            <el-button v-if="row.status === 'PENDING'" link type="success" @click="respond(row, true)">接受</el-button>
            <el-button v-if="row.status === 'PENDING'" link type="danger" @click="respond(row, false)">拒绝</el-button>
          </template>
          </el-table-column>
        </el-table>
      </PaginatedList>
    </div>
    <div v-if="!isTeacher">
      <div class="search-container">
          <el-select v-model="query.status" placeholder="选择状态" clearable @clear='handleReset'>
            <el-option v-for="(label, value) in REGISTRATION_STATUS" :key="value" :label="label" :value="value" />
          </el-select>
          <el-button type="primary" @click="handleSearch">查询</el-button>
          <el-button  type="primary" @click="openApply" icon="plus">报名竞赛</el-button>
      </div>

      <el-table v-loading="loading" :data="list" border stripe>
        <el-table-column prop="competitionTitle" label="竞赛名称" min-width="180" show-overflow-tooltip />
        <el-table-column prop="teamName" label="团队名称" min-width="150" show-overflow-tooltip />
        <el-table-column prop="leaderName" label="队长" width="110" show-overflow-tooltip />
        <el-table-column label="指导老师" min-width="130"><template #default="{ row }">{{ row.guidanceTeacherNames || '待分配' }}</template></el-table-column>
        <el-table-column label="成员数" width="80" align="center">
          <template #default="{ row }">{{ row.members?.length || 0 }}</template>
        </el-table-column>
        <el-table-column label="状态" width="100" align="center">
          <template #default="{ row }">
            <el-tag :type="statusTagType(row.status)">{{ REGISTRATION_STATUS[row.status] || row.status }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="applyTime" label="报名时间" width="170" align="center" />
        <el-table-column label="操作" width="230" fixed="right">
          <template #default="{ row }">
            <el-button link type="primary" @click="openDetail(row)">详情</el-button>
            <template v-if="isStudent && ['DRAFT', 'PENDING', 'REJECTED'].includes(row.status) && row.leaderId === currentUserId">
              <el-button link type="primary" @click="openEdit(row)">编辑</el-button>
              <el-button link type="danger" @click="handleCancel(row)">取消</el-button>
            </template>
            <template v-if="isStudent && row.leaderId === currentUserId">
              <el-button v-if="['DRAFT', 'REJECTED'].includes(row.status)" link type="success" @click="submitDraft(row)">正式提交</el-button>
              <el-button v-if="row.canAdjustMembers" link type="primary" @click="openRoster(row)">调整队员</el-button>
              <el-button v-if="row.status === 'APPROVED'" link type="danger" @click="reasonAction(row, 'withdraw')">申请退赛</el-button>
              <el-button v-if="['CANCELLED', 'WITHDRAWN'].includes(row.status)" link type="primary" @click="reasonAction(row, 'reapply')">重新申请</el-button>
            </template>
            <template v-if="isAdmin && row.status === 'PENDING'">
              <el-button link type="success" @click="openReview(row, 'APPROVED')">通过</el-button>
              <el-button link type="danger" @click="openReview(row, 'REJECTED')">驳回</el-button>
            </template>
            <el-button v-if="isAdmin && row.status === 'APPROVED'" link type="primary" @click="openTeacherAssignment(row)">选择指导老师</el-button>
          </template>
        </el-table-column>
      </el-table>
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

    <!-- 报名 / 编辑弹窗 -->
    <RegistrationRosterDialog
      ref="rosterDialogRef"
      :current-user-id="currentUserId"
      @saved="handleRegistrationSaved"
    />

    <RegistrationApplyDialog
      ref="applyDialogRef"
      :current-user-id="currentUserId"
      @saved="fetchList"
    />

    <!-- 详情弹窗 -->
    <RegistrationDetailDialog
      v-model="detailVisible"
      :detail="detail"
      :workflow="workflow"
      :is-student="isStudent"
      :is-admin="isAdmin"
      :current-user-id="currentUserId"
      @revoke="revoke"
      @withdrawal-review="withdrawalReview"
    />

    <TeacherAssignmentDialog ref="assignmentDialogRef" @saved="handleRegistrationSaved" />

    <!-- 审核弹窗 -->
    <RegistrationReviewDialog ref="reviewDialogRef" @saved="fetchList" />
  </div>
</template>

<script setup>
import PaginatedList from '@/components/PaginatedList.vue'
import { ref, reactive, computed, onMounted, watch } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { useRoute } from 'vue-router'
import PageHeader from '@/components/PageHeader.vue'
import PageContainer from '@/components/PageContainer.vue'
import RegistrationDetailDialog from './components/RegistrationDetailDialog.vue'
import RegistrationApplyDialog from './components/RegistrationApplyDialog.vue'
import RegistrationRosterDialog from './components/RegistrationRosterDialog.vue'
import TeacherAssignmentDialog from './components/TeacherAssignmentDialog.vue'
import RegistrationReviewDialog from './components/RegistrationReviewDialog.vue'
import { useUserStore } from '@/store/user'
import {
  pageRegistration,
  pageMyRegistration,
  cancelRegistration,
  getRegistration,
  submitRegistration,
  myInvitations,
  respondInvitation,
  revokeInvitation,
  registrationHistory,
  reapplyRegistration,
  requestWithdrawal,
  reviewWithdrawal,
} from '@/api/registration'
import { REGISTRATION_STATUS } from '@/constants/dict'

const userStore = useUserStore()
const route = useRoute()
const isTeacher = computed(() => userStore.role === 'TEACHER')
const isStudent = computed(() => userStore.role === 'STUDENT')
const isAdmin = computed(() => userStore.role === 'ADMIN' || userStore.role === 'MAJOR_ADMIN')
const currentUserId = computed(() => userStore.userInfo?.id)

const applyDialogRef = ref()
const rosterDialogRef = ref()
const assignmentDialogRef = ref()
const reviewDialogRef = ref()

function openApply() {
  applyDialogRef.value?.openApply()
}
function openEdit(row) {
  applyDialogRef.value?.openEdit(row)
}
function openRoster(row) {
  rosterDialogRef.value?.openRoster(row)
}
function openTeacherAssignment(row) {
  assignmentDialogRef.value?.openTeacherAssignment(row)
}
function openReview(row, action) {
  reviewDialogRef.value?.openReview(row, action)
}
function openApplyWithTeam(teamId) {
  applyDialogRef.value?.openApplyWithTeam(teamId)
}
function openApplyWithCompetition(competitionId) {
  applyDialogRef.value?.openApplyWithCompetition(competitionId)
}

const loading = ref(false)
const list = ref([])
const total = ref(0)
const query = reactive({ current: 1, size: 10, status: '' })

const invitations = ref([])
const workflow = ref({})
const detailVisible = ref(false)
const detail = ref({})

function statusTagType(status) {
  if (status === 'APPROVED') return 'success'
  if (status === 'REJECTED') return 'danger'
  return 'warning'
}

async function fetchList() {
  if (isTeacher.value) return
  loading.value = true
  try {
    const api = isStudent.value ? pageMyRegistration : pageRegistration
    const res = await api(query)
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
  query.status = ''
  fetchList()
}

async function loadInvitations() {
  if (isStudent.value) invitations.value = (await myInvitations()).data
}
async function openDetail(row) {
  const res = await getRegistration(row.id)
  detail.value = res.data
  workflow.value = (await registrationHistory(row.id)).data
  detailVisible.value = true
}
async function handleRegistrationSaved(registrationId) {
  await fetchList()
  if (detailVisible.value && detail.value.id === registrationId) await openDetail(detail.value)
}
async function respond(row, accept) {
  await respondInvitation(row.id, accept)
  ElMessage.success(accept ? '已接受邀请，请等待队长正式提交' : '已拒绝邀请')
  await loadInvitations(); await fetchList()
}
async function revoke(row) {
  await revokeInvitation(row.id)
  await openDetail(detail.value); await fetchList()
}
async function submitDraft(row) {
  await submitRegistration(row.id)
  ElMessage.success('已正式提交审核'); await fetchList()
}
async function reasonAction(row, action) {
  const titles = { withdraw: '申请退赛，由管理员审核', reapply: '重新申请仅限报名期，队友需重新确认' }
  try {
    const { value } = await ElMessageBox.prompt(titles[action], '请填写原因', { inputType: 'textarea', inputValidator: v => !!v?.trim() || '请填写原因' })
    const api = { withdraw: requestWithdrawal, reapply: reapplyRegistration }[action]
    await api(row.id, value)
    ElMessage.success('操作成功'); await fetchList()
  } catch (error) { if (error !== 'cancel' && error !== 'close') throw error }
}
async function withdrawalReview(row, result) {
  try {
    const { value } = await ElMessageBox.prompt(result === 'APPROVED' ? '批准后将结束指导并保留退赛记录' : '请填写驳回原因', '退赛审核', { inputType: 'textarea', inputValidator: v => result === 'APPROVED' || !!v?.trim() || '请填写原因' })
    await reviewWithdrawal(row.id, result, value)
    await openDetail(detail.value); await fetchList()
  } catch (error) { if (error !== 'cancel' && error !== 'close') throw error }
}

function handleCancel(row) {
  ElMessageBox.confirm(`确定取消报名「${row.teamName}」吗？`, '提示', { type: 'warning' })
    .then(async () => {
      await cancelRegistration(row.id)
      ElMessage.success('已取消报名')
      fetchList()
    })
    .catch(() => {})
}

watch(() => [route.query.detail, route.query.open], ([id]) => { if (id) openDetail({ id: Number(id) }) })
watch(() => route.query.invitation, () => loadInvitations())
watch(() => route.query.team, id => { if(id && isStudent.value)openApplyWithTeam(Number(id)) })
onMounted(() => {
  fetchList()
  loadInvitations()
  if (route.query.detail) openDetail({ id: Number(route.query.detail) })
  const cid = route.query.competitionId
  if(route.query.team && isStudent.value){openApplyWithTeam(Number(route.query.team));return}
  if (cid && isStudent.value) {
    openApplyWithCompetition(Number(cid))
  }
})
</script>

<style scoped>
.search-form {
  margin-bottom: var(--spacing-sm);
}

.search-form :deep(.el-form-item) {
  margin-bottom: var(--spacing-md);
}

.pagination-wrapper {
  display: flex;
  justify-content: flex-end;
  margin-top: var(--spacing-md);
}
</style>
