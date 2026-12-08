<template>
  <div>
    <div class="search-container">
      <el-input
        v-model="query.keyword"
        placeholder="搜索姓名或用户名"
        clearable
        @clear="search"
        @keyup.enter="search"
      />
      <el-input
        v-model="query.className"
        placeholder="输入完整班级名称"
        clearable
        @clear="search"
        @keyup.enter="search"
      />
      <el-select
        v-model="query.majorId"
        placeholder="所属专业"
        clearable
      >
        <el-option
          v-for="m in allowedMajors"
          :key="m.id"
          :label="m.name"
          :value="m.id"
        />
      </el-select>
      <el-select
        v-model="query.status"
        placeholder="状态"
        clearable
      >
        <el-option label="启用" :value="1" />
        <el-option label="停用" :value="0" />
      </el-select>
      <el-button type="primary" @click="search">查询</el-button>
      <el-button type="primary" icon="plus" @click="open()">新增学生</el-button>
    </div>


    <el-row v-loading="loading" :gutter="16" class="student-grid">
      <el-col
        v-for="s in rows"
        :key="s.id"
        :xs="24"
        :sm="12"
        :md="8"
        :lg="6"
      >
        <el-card shadow="never" class="student-card">
          <div class="card-top">
            <div class="avatar" :style="avatarStyle(s.id ?? s.username)">
              {{ (s.realName || s.username || '?').slice(0, 1) }}
            </div>
            <div class="identity">
              <div class="name-row">
                <span class="name" :title="s.realName">{{
                  s.realName || '未填写姓名'
                }}</span>
                <span :class="['status', s.status === 1 ? 'on' : 'off']">
                  <i></i>{{ s.status === 1 ? '启用' : '停用' }}
                </span>
              </div>
              <div class="account">{{ s.username }}</div>
            </div>
          </div>

          <div class="tags">
            <el-tag round size="small" :type="s.majorName ? 'primary' : 'info'">
              {{ s.majorName || '专业未配置' }}
            </el-tag>
            <el-tag round size="small" :type="s.className ? 'primary' : 'info'">
              {{ s.className || '班级未配置' }}
            </el-tag>
          </div>

          <div class="card-actions">
            <el-button size="small" type="primary" plain @click="open(s)"
              >编辑</el-button
            >
          </div>
        </el-card>
      </el-col>
    </el-row>

    <el-empty
      v-if="!loading && !rows.length"
      :description="hasQuery ? '未找到匹配的学生' : '暂无学生数据'"
    />

      <el-pagination
        v-model:current-page="query.current"
        v-model:page-size="query.size"
        :total="total"
        :page-sizes="[12, 24, 48]"
        layout="total, sizes, prev, pager, next, jumper"
        @size-change="load"
        @current-change="load"
      />
    <StudentFormDialog ref="formDialogRef" :majors="majors" @saved="load" />
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import { pageStudent } from '@/api/student'
import { listMajors } from '@/api/teacher'
import { useUserStore } from '@/store/user'
import { avatarStyle } from '@/utils/avatar'
import StudentFormDialog from './components/StudentFormDialog.vue'
const user = useUserStore()
const rows = ref([]),
  total = ref(0),
  loading = ref(false),
  majors = ref([]),
  formDialogRef = ref()
const query = reactive({
  keyword: '',
  className: '',
  majorId: null,
  status: null,
  current: 1,
  size: 12,
})
const hasQuery = computed(
  () => !!(query.keyword || query.className || query.majorId || query.status !== null)
)
const allowedMajors = computed(() =>
  majors.value.filter(
    (m) => user.role !== 'MAJOR_ADMIN' || m.id === user.userInfo?.majorId
  )
)
async function load() {
  loading.value = true
  try {
    const res = await pageStudent(query)
    rows.value = res.data.records
    total.value = res.data.total
  } finally {
    loading.value = false
  }
}
function search() {
  query.current = 1
  load()
}
function open(row) {
  formDialogRef.value?.open(row)
}
onMounted(async () => {
  const res = await listMajors()
  majors.value = res.data
  await load()
})
</script>

<style scoped>
.toolbar {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  flex-wrap: wrap;
  margin-bottom: var(--spacing-md);
}
.search-input {
  width: 210px;
}
.select-input {
  width: 150px;
}
.select-status {
  width: 110px;
}
.spacer {
  flex: 1;
}
.summary {
  margin-bottom: var(--spacing-sm);
  font-size: var(--font-size-small);
  color: var(--color-text-placeholder);
}
.student-grid {
  min-height: 160px;
  row-gap: var(--spacing-md);
}
.student-card {
  height: 100%;
  border: 1px solid var(--color-border-light);
  border-radius: var(--radius-large);
  transition: border-color 0.2s ease, box-shadow 0.2s ease,
    transform 0.2s ease;
}
.student-card:hover {
  border-color: var(--el-color-primary-light-7);
  box-shadow: 0 8px 24px rgba(47, 107, 237, 0.12);
  transform: translateY(-2px);
}
.student-card :deep(.el-card__body) {
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 12px;
}
.card-top {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}
.avatar {
  flex: none;
  width: 46px;
  height: 46px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  font-weight: 600;
  color: #fff;
  letter-spacing: 1px;
}
.identity {
  flex: 1;
  min-width: 0;
}
.name-row {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  min-width: 0;
}
.name {
  font-size: var(--font-size-large);
  font-weight: 600;
  color: var(--color-text);
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.status {
  flex: none;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: var(--font-size-small);
}
.status i {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background-color: currentColor;
}
.status.on {
  color: var(--color-success);
}
.status.off {
  color: var(--color-text-placeholder);
}
.account {
  margin-top: 2px;
  font-size: var(--font-size-small);
  color: var(--color-text-placeholder);
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-xs);
  margin-top: 14px;
}
.tags :deep(.el-tag) {
  max-width: 100%;
}
.tags :deep(.el-tag__content) {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.field {
  display: flex;
  align-items: flex-start;
  gap: var(--spacing-sm);
  margin-top: 10px;
  font-size: 13px;
  line-height: 1.6;
}
.field-label {
  flex: none;
  color: var(--color-text-placeholder);
}
.field-value {
  color: var(--color-text-secondary);
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.card-actions {
  display: flex;
  justify-content: flex-end;
  gap: var(--spacing-sm);
  margin-top: 14px;
  padding-top: 12px;
  border-top: 1px dashed var(--color-border-light);
}
.pagination-wrapper {
  display: flex;
  justify-content: flex-end;
  margin-top: var(--spacing-md);
}
</style>
