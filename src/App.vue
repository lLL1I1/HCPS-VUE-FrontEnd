<template>
  <div class="container">
    <ProjectBrowser 
      v-if="currentView === 'home' || currentView === 'project'" 
      :projects="projects"
      :current-project="currentProject"
      @create-project="createProject"
      @delete-project="deleteProject"
      @select-project="selectProject"
    />
    
    <div class="main-content">
      <HomeView 
        v-if="currentView === 'home'"
        :projects="projects"
        @create-project="createProject"
        @select-project="selectProject"
      />
      
      <ProjectView 
        v-if="currentView === 'project' && currentProject"
        :project="currentProject"
        @select-diagram="selectDiagram"
        @update-project="handleUpdateProject"
      />
      
      <DiagramEditor 
        v-if="currentView === 'diagram' && currentDiagram && currentDiagramType !== 'requirement' && currentDiagramType !== 'risk'"
        :diagram="currentDiagram"
        :diagram-type="currentDiagramType"
        @back-to-project="backToProject"
        @select-element="handleSelectElement"
        @open-properties="handleOpenProperties"
      />
      
      <RequirementRiskEditor 
        v-if="currentView === 'diagram' && currentDiagram && (currentDiagramType === 'requirement' || currentDiagramType === 'risk')"
        ref="requirementRiskEditor"
        :diagram="currentDiagram"
        :diagram-type="currentDiagramType"
        @back-to-project="backToProject"
        @select-element="handleSelectElement"
        @open-properties="handleOpenProperties"
      />
    </div>
    
    <ElementsPanel 
      v-if="currentView === 'diagram' && currentDiagramType !== 'requirement' && currentDiagramType !== 'risk'"
      :diagram-type="currentDiagramType"
    />
    
    <RequirementRiskPanel 
      v-if="currentView === 'diagram' && (currentDiagramType === 'requirement' || currentDiagramType === 'risk')"
      :diagram-type="currentDiagramType"
      @switch-mode="handleSwitchMode"
    />
    
    <PropertiesPanel
      v-if="currentView === 'diagram' && showPropertiesPanel && currentDiagramType !== 'requirement' && currentDiagramType !== 'risk'"
      :element="selectedElement"
      @update-element="handleUpdateElement"
      @close="showPropertiesPanel = false"
    />
  </div>
</template>

<script>
import { ref, reactive } from 'vue'
import ProjectBrowser from './components/ProjectBrowser.vue'
import HomeView from './components/HomeView.vue'
import ProjectView from './components/ProjectView.vue'
import DiagramEditor from './components/DiagramEditor.vue'
import ElementsPanel from './components/ElementsPanel.vue'
import PropertiesPanel from './components/PropertiesPanel.vue'
import RequirementRiskEditor from './components/RequirementRiskEditor.vue'
import RequirementRiskPanel from './components/RequirementRiskPanel.vue'

export default {
  name: 'App',
  components: {
    ProjectBrowser,
    HomeView,
    ProjectView,
    DiagramEditor,
    ElementsPanel,
    PropertiesPanel,
    RequirementRiskEditor,
    RequirementRiskPanel
  },
  setup() {
    const currentView = ref('home')
    const currentProject = ref(null)
    const currentDiagram = ref(null)
    const currentDiagramType = ref('')
    const selectedElement = ref(null)
    const showPropertiesPanel = ref(false)
    
    const projects = reactive([
      { id: 1, name: '示例项目1', createdAt: new Date() },
      { id: 2, name: '示例项目2', createdAt: new Date() }
    ])
    
    const createProject = (projectName) => {
      const newProject = {
        id: Date.now(),
        name: projectName,
        createdAt: new Date(),
        diagrams: []
      }
      projects.push(newProject)
      selectProject(newProject)
    }
    
    const deleteProject = (projectId) => {
      const index = projects.findIndex(p => p.id === projectId)
      if (index !== -1) {
        projects.splice(index, 1)
        if (currentProject.value && currentProject.value.id === projectId) {
          currentView.value = 'home'
          currentProject.value = null
        }
      }
    }
    
    const handleUpdateProject = (updatedProject) => {
      const index = projects.findIndex(p => p.id === updatedProject.id)
      if (index !== -1) {
        projects[index] = updatedProject
        currentProject.value = updatedProject
      }
    }
    
    const selectProject = (project) => {
      currentProject.value = project
      currentView.value = 'project'
    }
    
    const selectDiagram = (diagramTypeInfo) => {
      currentDiagramType.value = diagramTypeInfo.type
      const baseData = {
        id: Date.now(),
        type: diagramTypeInfo.type,
        name: diagramTypeInfo.name
      }
      
      // 为需求推导和风险分析图添加特殊的数据结构
      if (diagramTypeInfo.type === 'requirement' || diagramTypeInfo.type === 'risk') {
        currentDiagram.value = {
          ...baseData,
          flowBoxes: [],
          stepArrows: []
        }
      } else {
        currentDiagram.value = {
          ...baseData,
          elements: [],
          relationships: []
        }
      }
      currentView.value = 'diagram'
    }
    
    const backToProject = () => {
      currentView.value = 'project'
      currentDiagram.value = null
      currentDiagramType.value = ''
      selectedElement.value = null
    }
    
    const handleSelectElement = (element) => {
      selectedElement.value = element
    }
    
    const handleOpenProperties = (element) => {
      selectedElement.value = element
      showPropertiesPanel.value = true
    }
    
    const handleUpdateElement = (updatedElement) => {
      selectedElement.value = updatedElement
      if (!currentDiagram.value) return

      if (updatedElement.type === 'entity') {
        const entity = currentDiagram.value.elements.find(e => e.id === updatedElement.data.id)
        if (entity) {
          Object.assign(entity, updatedElement.data)
        }
      } else if (updatedElement.type === 'relationship') {
        const relationship = currentDiagram.value.relationships.find(r => r.id === updatedElement.data.id)
        if (relationship) {
          Object.assign(relationship, updatedElement.data)
        }
      }
    }
    
    const handleSwitchMode = (mode) => {
      if (requirementRiskEditor.value) {
        requirementRiskEditor.value.setMode(mode)
      }
    }
    
    return {
      currentView,
      currentProject,
      currentDiagram,
      currentDiagramType,
      selectedElement,
      showPropertiesPanel,
      projects,
      createProject,
      deleteProject,
      handleUpdateProject,
      selectProject,
      selectDiagram,
      backToProject,
      handleSelectElement,
      handleOpenProperties,
      handleUpdateElement,
      handleSwitchMode
    }
  }
}
</script>