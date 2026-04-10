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
        v-if="currentView === 'diagram' && currentDiagram"
        :diagram="currentDiagram"
        :diagram-type="currentDiagramType"
        @back-to-project="backToProject"
        @select-element="handleSelectElement"
        @open-properties="handleOpenProperties"
      />
    </div>
    
    <ElementsPanel 
      v-if="currentView === 'diagram'"
      :diagram-type="currentDiagramType"
    />
    
    <PropertiesPanel
      v-if="currentView === 'diagram' && showPropertiesPanel"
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

export default {
  name: 'App',
  components: {
    ProjectBrowser,
    HomeView,
    ProjectView,
    DiagramEditor,
    ElementsPanel,
    PropertiesPanel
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
      currentDiagram.value = {
        id: Date.now(),
        type: diagramTypeInfo.type,
        name: diagramTypeInfo.name,
        elements: [],
        relationships: []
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
      handleUpdateElement
    }
  }
}
</script>