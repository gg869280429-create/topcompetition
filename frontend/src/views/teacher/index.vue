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
      <el-button type="primary" @click="search">查询</el-button>
      <el-button type="primary" icon="plus" @click="open()">新增教师</el-button>
    </div>


    <el-row v-loading="loading" :gutter="16" class="teacher-grid">
      <el-col
        v-for="t in rows"
        :key="t.id"
        :xs="24"
        :sm="12"
        :md="6"
        :lg="4"
      >
        <el-card shadow="never" class="teacher-card">
          <div class="card-top">
            <div class="avatar" :style="avatarStyle(t.id ?? t.username)">
              {{ (t.realName || t.username || '?').slice(0, 1) }}
            </div>
            <div class="identity">
              <div class="name-row">
                <span class="name" :title="t.realName">{{
                  t.realName || '未填写姓名'
                }}</span>
                <span :class="['status', t.status === 1 ? 'on' : 'off']">
                  <i></i>{{ t.status === 1 ? '启用' : '停用' }}
                </span>
              </div>
              <div class="account">{{ t.username }}</div>
            </div>
          </div>

          <div class="tags">
            <el-tag round size="small" :type="t.majorName ? 'primary' : 'info'">
              {{ t.majorName || '专业未配置' }}
            </el-tag>
          </div>

          <div class="expertise">
            <div class="expertise-label">擅长方向</div>
            <div class="expertise-text clamp" :title="t.expertise">
              {{ t.expertise || '暂未填写' }}
            </div>
          </div>

          <div class="card-actions">
            <el-button size="small" @click="detail(t)">详情</el-button>
            <el-button size="small" type="primary" plain @click="open(t)"
              >编辑</el-button
            >
          </div>
        </el-card>
      </el-col>
    </el-row>

    <el-empty
      v-if="!loading && !rows.length"
      :description="query.keyword ? '未找到匹配的教师' : '暂无教师数据'"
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
    <TeacherFormDialog ref="formDialogRef" :majors="majors" @saved="load" />
    <TeacherDetailDialog ref="detailDialogRef" />
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { pageTeacher, listMajors } from '@/api/teacher'
import TeacherFormDialog from './components/TeacherFormDialog.vue'
import TeacherDetailDialog from './components/TeacherDetailDialog.vue'
import { avatarStyle } from '@/utils/avatar'
const rows = ref([]),
  total = ref(0),
  loading = ref(false),
  majors = ref([]),
  formDialogRef = ref(),
  detailDialogRef = ref()
const query = reactive({ keyword: '', current: 1, size: 12 })
async function load() {
  loading.value = true
  try {
    const res = await pageTeacher(query)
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
function detail(row) {
  detailDialogRef.value?.detail(row)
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
  width: 260px;
}
.spacer {
  flex: 1;
}
.summary {
  margin-bottom: var(--spacing-sm);
  font-size: var(--font-size-small);
  color: var(--color-text-placeholder);
}
.teacher-grid {
  min-height: 160px;
  row-gap: var(--spacing-md);
}
.teacher-card {
  height: 100%;
  border: 1px solid var(--color-border-light);
  border-radius: var(--radius-large);
  transition: border-color 0.2s ease, box-shadow 0.2s ease,
    transform 0.2s ease;
}
.teacher-card:hover {
  border-color: var(--el-color-primary-light-7);
  box-shadow: 0 8px 24px rgba(47, 107, 237, 0.12);
  transform: translateY(-2px);
}
.teacher-card :deep(.el-card__body) {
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
.expertise {
  flex: 1;
  margin-top: 10px;
}
.expertise-label {
  font-size: var(--font-size-small);
  color: var(--color-text-placeholder);
  margin-bottom: 2px;
}
.expertise-text {
  font-size: 13px;
  line-height: 1.6;
  color: var(--color-text-secondary);
  min-height: 3.2em;
}
.clamp {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.card-actions {
  display: flex;
  justify-content: flex-end;
  gap: var(--spacing-sm);
  padding-top: 12px;
  border-top: 1px dashed var(--color-border-light);
}
</style>
