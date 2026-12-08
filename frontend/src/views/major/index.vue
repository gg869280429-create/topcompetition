<template>
  <div>
    <div class="search-container">
      <el-input
        v-model="keyword"
        placeholder="搜索专业名称"
        clearable
        @clear="load"
        @keyup.enter="load"
      />
      <el-button type="primary" @click="load">查询</el-button>
      <el-button type="primary" icon="plus" @click="open()">新增专业</el-button>
    </div>

    <div class="summary">共 {{ rows.length }} 个专业</div>

    <el-row v-loading="loading" :gutter="16" class="major-grid">
      <el-col
        v-for="c in rows"
        :key="c.id"
        :xs="24"
        :sm="12"
        :md="8"
        :lg="6"
      >
        <el-card shadow="never" class="major-card">
          <div class="card-top">
            <div class="avatar" :style="avatarStyle(c.id ?? c.name)">
              {{ (c.name || '?').slice(0, 1) }}
            </div>
            <div class="identity">
              <div class="name" :title="c.name">{{ c.name }}</div>
              <div class="meta">专业编号 #{{ c.id }}</div>
            </div>
          </div>

          <div class="card-actions">
            <el-button size="small" @click="open(c)">编辑</el-button>
            <el-button size="small" type="danger" plain @click="remove(c)"
              >删除</el-button
            >
          </div>
        </el-card>
      </el-col>
    </el-row>

    <el-empty
      v-if="!loading && !rows.length"
      :description="keyword ? '未找到匹配的专业' : '暂无专业数据'"
    />

    <el-dialog
      v-model="visible"
      :title="form.id ? '编辑专业' : '新增专业'"
      width="440px"
      :close-on-click-modal="false"
    >
      <el-form label-width="80px" @submit.prevent="save">
        <el-form-item label="专业名称" required>
          <el-input
            v-model="form.name"
            maxlength="64"
            show-word-limit
            placeholder="请输入专业名称"
            @keyup.enter="save"
          />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="visible = false">取消</el-button>
        <el-button type="primary" :loading="saving" @click="save"
          >保存</el-button
        >
      </template>
    </el-dialog>
  </div>
</template>
<script setup>
import { ref, reactive, onMounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { listMajor, createMajor, updateMajor, deleteMajor } from '@/api/major'
import { avatarStyle } from '@/utils/avatar'
const rows = ref([]),
  keyword = ref(''),
  loading = ref(false),
  visible = ref(false),
  saving = ref(false)
const form = reactive({ id: null, name: '' })

async function load() {
  loading.value = true
  try {
    rows.value = (await listMajor({ keyword: keyword.value })).data
  } finally {
    loading.value = false
  }
}
function open(row) {
  form.id = row?.id || null
  form.name = row?.name || ''
  visible.value = true
}
async function save() {
  if (!form.name.trim()) {
    ElMessage.warning('请输入专业名称')
    return
  }
  saving.value = true
  try {
    if (form.id)
      await updateMajor(form.id, {
        name: form.name.trim(),
      })
    else
      await createMajor({
        name: form.name.trim(),
      })
    visible.value = false
    ElMessage.success('保存成功')
    await load()
  } finally {
    saving.value = false
  }
}
async function remove(row) {
  try {
    await ElMessageBox.confirm(
      `确认删除专业「${row.name}」？有关联记录时无法删除。`,
      '删除专业',
      { type: 'warning' }
    )
    await deleteMajor(row.id)
    ElMessage.success('删除成功')
    await load()
  } catch (e) {
    if (e !== 'cancel' && e !== 'close') throw e
  }
}
onMounted(load)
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
.major-grid {
  min-height: 160px;
  row-gap: var(--spacing-md);
}
.major-card {
  height: 100%;
  border: 1px solid var(--color-border-light);
  border-radius: var(--radius-large);
  transition: border-color 0.2s ease, box-shadow 0.2s ease,
    transform 0.2s ease;
}
.major-card:hover {
  border-color: var(--el-color-primary-light-7);
  box-shadow: 0 8px 24px rgba(47, 107, 237, 0.12);
  transform: translateY(-2px);
}
.major-card :deep(.el-card__body) {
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
.name {
  font-size: var(--font-size-large);
  font-weight: 600;
  color: var(--color-text);
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.meta {
  margin-top: 2px;
  font-size: var(--font-size-small);
  color: var(--color-text-placeholder);
}
.card-actions {
  display: flex;
  justify-content: flex-end;
  gap: var(--spacing-sm);
  margin-top: 18px;
  padding-top: 12px;
  border-top: 1px dashed var(--color-border-light);
}
</style>
