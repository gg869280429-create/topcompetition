<template>
  <div>
      <el-alert class="rule-alert" type="info" :closable="false" title="报名统计不含待成员确认的草稿；有效参赛仅计审核通过且竞赛未取消的团队；获奖仅计审核通过且未撤销记录。" />
      <StatisticsCards
        :featured="featured"
        :details="details"
        :loading="loading"
      />

      <el-row :gutter="16">
        <el-col :xs="24" :lg="12">
          <el-card shadow="never" class="chart-card">
            <template #header>竞赛状态分布</template>
            <StatisticsChart :option="statusOption" />
          </el-card>
        </el-col>
        <el-col :xs="24" :lg="12">
          <el-card shadow="never" class="chart-card">
            <template #header>获奖等级分布</template>
            <StatisticsChart :option="awardOption" />
          </el-card>
        </el-col>
      </el-row>

      <el-row :gutter="16">
        <el-col :span="24">
          <el-card shadow="never" class="chart-card">
            <template #header>各专业报名分布</template>
            <StatisticsChart :option="majorOption" tall />
          </el-card>
        </el-col>
      </el-row>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { getStatisticsOverview } from '@/api/statistics'
import { COMPETITION_STATUS, AWARD_LEVEL } from '@/constants/dict'
import StatisticsCards from './components/StatisticsCards.vue'
import StatisticsChart from './components/StatisticsChart.vue'
import { pieOption, barOption } from './chartOptions'

const loading = ref(false)
const overview = ref({})

const featured = computed(() => [
  {
    label: '竞赛总数',
    value: overview.value.competitionCount ?? 0,
    icon: 'Trophy',
    color: '#2f6bed',
  },
  {
    label: '报名团队数',
    value: overview.value.registrationCount ?? 0,
    icon: 'UserFilled',
    color: '#13c2c2',
  },
  {
    label: '有效参赛团队数',
    value: overview.value.effectiveRegistrationCount ?? 0,
    icon: 'Flag',
    color: '#52c41a',
  },
  {
    label: '获奖成果数',
    value: overview.value.awardCount ?? 0,
    icon: 'Medal',
    color: '#fa8c16',
  },
])

const details = computed(() => [
  { label: '报名人数（按竞赛去重）', value: overview.value.registrationPeopleCount ?? 0 },
  { label: '获奖团队数', value: overview.value.awardTeamCount ?? 0 },
  { label: '获奖学生数', value: overview.value.awardStudentCount ?? 0 },
  { label: '教师指导成果数', value: overview.value.teacherAchievementCount ?? 0 },
  { label: '学生人数', value: overview.value.studentCount ?? 0 },
  { label: '教师人数', value: overview.value.teacherCount ?? 0 },
  { label: '指导中团队', value: overview.value.guidanceCount ?? 0 },
])

const statusOption = computed(() =>
  pieOption(overview.value.competitionStatus, COMPETITION_STATUS)
)
const awardOption = computed(() =>
  pieOption(overview.value.awardLevel, AWARD_LEVEL)
)
const majorOption = computed(() => barOption(overview.value.registrationMajor))

async function fetchData() {
  loading.value = true
  try {
    const res = await getStatisticsOverview()
    overview.value = res.data
  } finally {
    loading.value = false
  }
}

onMounted(fetchData)
</script>

<style scoped>
.rule-alert {
  margin-bottom: var(--spacing-lg);
  border-radius: 8px;
}
.chart-card {
  margin-bottom: var(--spacing-lg);
  border: none;
  border-radius: 12px;
}
.chart-card :deep(.el-card__header) {
  font-size: var(--font-size-large);
  font-weight: 600;
  padding: 18px 24px;
  border-bottom: 1px solid #f2f4f8;
}
.chart-card :deep(.el-card__body) {
  padding: 20px 24px;
}
</style>
