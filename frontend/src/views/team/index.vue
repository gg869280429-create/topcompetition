<template>
  <div>
    <div class="search-container">
      <el-button type="primary" @click="openCreate">创建队伍</el-button>
    </div>
    <PageContainer v-if="invitations.length">
      <h3>待处理邀请</h3>
      <PaginatedList :items="invitations" v-slot="{ items }">
        <el-table :data="items" border
          ><el-table-column prop="name" label="队伍" /><el-table-column
            prop="inviterName"
            label="邀请人"
          /><el-table-column label="操作" width="200"
            ><template #default="{ row }"
              ><el-button link @click="openDetail(row.teamId)">查看</el-button
              ><el-button
                link
                type="success"
                :disabled="busy"
                @click="respond(row.teamId, true)"
                >接受</el-button
              ><el-button
                link
                type="danger"
                :disabled="busy"
                @click="respond(row.teamId, false)"
                >拒绝</el-button
              ></template
            ></el-table-column
          ></el-table
        >
      </PaginatedList>
      <p class="team-hint">
        接受组队后，确认的队长可使用当前名单报名多个团队赛；每次报名独立保存名单，并通知参赛成员。
      </p>
    </PageContainer>
    <PageContainer v-loading="loading">
      <el-empty
        v-if="!teams.length"
        description="还没有队伍，创建队伍或接受同学的邀请"
      />
      <PaginatedList v-else :items="teams" v-slot="{ items }">
        <el-table :data="items" border stripe>
          <el-table-column prop="name" label="队伍名称" min-width="180" />
          <el-table-column label="状态" width="120"
            ><template #default="{ row }"
              ><el-tag :type="row.status === 'READY' ? 'success' : 'info'">{{
                statusNames[row.status]
              }}</el-tag></template
            ></el-table-column
          >
          <el-table-column prop="memberCount" label="已加入人数" width="120" />
          <el-table-column label="队长" min-width="130"
            ><template #default="{ row }">{{
              row.captainName ||
              (row.nominatedCaptainId ? '等待本人确认' : '尚未指定')
            }}</template></el-table-column
          >
          <el-table-column label="操作" min-width="250"
            ><template #default="{ row }"
              ><el-button link type="primary" @click="openDetail(row.id)"
                >队伍详情</el-button
              ><el-button
                v-if="row.nominatedCaptainId === userId"
                link
                type="success"
                @click="openDetail(row.id)"
                >确认队长</el-button
              ><el-button
                v-if="row.status === 'READY' && row.captainId === userId"
                link
                type="success"
                @click="goRegister(row)"
                >报名团队赛</el-button
              ></template
            ></el-table-column
          >
        </el-table>
      </PaginatedList>
    </PageContainer>
    <TeamCreateDialog
      ref="createDialogRef"
      :current-user-id="userId"
      @created="handleCreated"
    />
    <TeamDetailDialog
      ref="detailDialogRef"
      :current-user-id="userId"
      @changed="load"
    />
  </div>
</template>
<script setup>
import PaginatedList from '@/components/PaginatedList.vue'
import { computed, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import { useUserStore } from '@/store/user'
import PageContainer from '@/components/PageContainer.vue'
import TeamCreateDialog from './components/TeamCreateDialog.vue'
import TeamDetailDialog from './components/TeamDetailDialog.vue'
import { myTeams, teamInvitations, respondTeamInvitation } from '@/api/team'
const route = useRoute(),
  router = useRouter(),
  store = useUserStore(),
  userId = computed(() => store.userInfo?.id)
const teams = ref([]),
  invitations = ref([]),
  loading = ref(false),
  busy = ref(false)
const createDialogRef = ref(),
  detailDialogRef = ref()
const statusNames = { FORMING: '组队中', READY: '可报名', DISBANDED: '已解散' }
async function load() {
  loading.value = true
  try {
    const [a, b] = await Promise.all([myTeams(), teamInvitations()])
    teams.value = a.data
    invitations.value = b.data
  } finally {
    loading.value = false
  }
}
function openCreate() {
  createDialogRef.value?.openCreate()
}
function openDetail(id) {
  detailDialogRef.value?.openDetail(id)
}
async function handleCreated(id) {
  await load()
  await openDetail(id)
}
async function respond(id, accepted) {
  if (busy.value) return
  busy.value = true
  try {
    await respondTeamInvitation(id, accepted)
    ElMessage.success(accepted ? '已加入队伍' : '已拒绝邀请')
    await load()
    detailDialogRef.value?.syncAfterInvitation(id, accepted)
  } finally {
    busy.value = false
  }
}
function goRegister(team) {
  router.push({
    path: '/registration',
    query: { team: team.id, open: Date.now() },
  })
}
watch(
  () => [route.query.detail, route.query.open],
  ([id]) => {
    if (id) openDetail(Number(id))
  }
)
onMounted(async () => {
  await load()
  if (route.query.detail) await openDetail(Number(route.query.detail))
})
</script>
<style scoped>
h3 {
  margin: 0 0 16px;
}
.team-hint {
  font-size: 13px;
  color: var(--color-text-secondary);
  line-height: 1.7;
}
</style>
