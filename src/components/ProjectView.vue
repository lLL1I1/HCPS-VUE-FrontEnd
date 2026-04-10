<template>
  <div class="project-view">
    <div class="project-header">
      <h2 v-if="!editingName" @dblclick="startEditName">{{ project.name }}</h2>
      <input
        v-else
        ref="nameInput"
        v-model="editedName"
        class="name-input"
        @blur="saveName"
        @keyup.enter="saveName"
        @keyup.escape="cancelEdit"
      />
      <p>创建时间: {{ formatDate(project.createdAt) }}</p>
    </div>
    
    <div class="diagram-selection">
      <h3>选择视图类型</h3>
      <div class="diagram-grid">
        <div 
          v-for="diagram in diagramTypes" 
          :key="diagram.type"
          class="diagram-card"
          @click="selectDiagram(diagram)"
        >
          <div class="diagram-icon">{{ diagram.icon }}</div>
          <h4>{{ diagram.name }}</h4>
          <p>{{ diagram.description }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { inject, ref, nextTick } from 'vue'

export default {
  name: 'ProjectView',
  props: {
    project: {
      type: Object,
      required: true
    }
  },
  emits: ['select-diagram', 'update-project'],
  setup(props, { emit }) {
    const diagramTypes = [
      { type: 'collaboration', name: '协作图', icon: '👥', description: '展示系统组件之间的协作关系' },
      { type: 'problem', name: '问题图', icon: '❓', description: '识别和分析系统面临的问题' },
      { type: 'goal', name: '目标图', icon: '🎯', description: '定义系统的目标和需求' },
      { type: 'human', name: '人类组件图', icon: '👤', description: '描述人类参与者和他们的角色' },
      { type: 'software', name: '智能软件组件图', icon: '💻', description: '展示智能软件组件及其关系' },
      { type: 'physical', name: '物理组件图', icon: '🔧', description: '描述物理硬件组件和连接' },
      { type: 'security', name: '安全需求图', icon: '🔒', description: '定义安全需求和防护措施' },
      { type: 'requirement', name: '需求分析与推导', icon: '📋', description: '需求分析与推导过程' },
      { type: 'risk', name: '安全需求与风险分析', icon: '⚠️', description: '安全需求与风险分析' }
    ]
    
    const editingName = ref(false)
    const editedName = ref('')
    const nameInput = ref(null)
    
    const startEditName = async () => {
      editingName.value = true
      editedName.value = props.project.name
      await nextTick()
      if (nameInput.value) {
        nameInput.value.focus()
        nameInput.value.select()
      }
    }
    
    const saveName = () => {
      if (editedName.value.trim() && editedName.value !== props.project.name) {
        emit('update-project', { ...props.project, name: editedName.value.trim() })
      }
      editingName.value = false
    }
    
    const cancelEdit = () => {
      editingName.value = false
    }
    
    const selectDiagram = (diagramType) => {
      emit('select-diagram', diagramType)
    }
    
    const formatDate = (date) => {
      return new Date(date).toLocaleDateString('zh-CN')
    }
    
    return {
      diagramTypes,
      selectDiagram,
      formatDate,
      editingName,
      editedName,
      nameInput,
      startEditName,
      saveName,
      cancelEdit
    }
  }
}
</script>

<style scoped>
.project-view {
  padding: 30px;
  height: 100%;
  overflow-y: auto;
}

.project-header {
  margin-bottom: 40px;
  text-align: center;
}

.project-header h2 {
  color: #2c3e50;
  font-size: 2rem;
  margin-bottom: 10px;
  cursor: pointer;
}

.project-header h2:hover {
  color: #3498db;
}

.name-input {
  font-size: 2rem;
  color: #2c3e50;
  border: 2px solid #3498db;
  border-radius: 8px;
  padding: 5px 15px;
  text-align: center;
  outline: none;
  width: auto;
  max-width: 80%;
}

.project-header p {
  color: #7f8c8d;
  font-size: 1.1rem;
}

.diagram-selection h3 {
  color: #2c3e50;
  margin-bottom: 30px;
  text-align: center;
  font-size: 1.5rem;
}

.diagram-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 25px;
  max-width: 1200px;
  margin: 0 auto;
}

.diagram-card {
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  padding: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
}

.diagram-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
  border-color: #3498db;
}

.diagram-icon {
  font-size: 3rem;
  margin-bottom: 15px;
}

.diagram-card h4 {
  color: #2c3e50;
  font-size: 1.3rem;
  margin-bottom: 10px;
}

.diagram-card p {
  color: #7f8c8d;
  line-height: 1.5;
}
</style>