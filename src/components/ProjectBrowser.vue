<template>
  <div class="sidebar">
    <h3>项目浏览器</h3>
    
    <div class="project-actions">
      <button class="btn btn-primary" @click="$emit('create-project', '新项目')">
        创建项目
      </button>
    </div>
    
    <div class="projects-list">
      <div 
        v-for="project in projects" 
        :key="project.id"
        class="project-item"
        :class="{ active: currentProject && currentProject.id === project.id }"
        @click="$emit('select-project', project)"
      >
        <span>{{ project.name }}</span>
        <button 
          class="btn-delete"
          @click.stop="$emit('delete-project', project.id)"
          title="删除项目"
        >
          ×
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProjectBrowser',
  props: {
    projects: {
      type: Array,
      default: () => []
    },
    currentProject: {
      type: Object,
      default: null
    }
  },
  emits: ['create-project', 'delete-project', 'select-project']
}
</script>

<style scoped>
.project-actions {
  margin-bottom: 20px;
}

.projects-list {
  margin-top: 20px;
}

.project-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  margin: 5px 0;
  background-color: #34495e;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
  min-width: 0;
}

.project-item span {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  margin-right: 10px;
}

.project-item:hover {
  background-color: #4a6b8a;
}

.project-item.active {
  background-color: #3498db;
}

.btn-delete {
  background: none;
  border: none;
  color: #e74c3c;
  font-size: 18px;
  cursor: pointer;
  padding: 2px 6px;
  border-radius: 3px;
}

.btn-delete:hover {
  background-color: rgba(231, 76, 60, 0.2);
}
</style>