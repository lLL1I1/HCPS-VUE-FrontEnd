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
      />
      
      <DiagramEditor 
        v-if="currentView === 'diagram' && currentDiagram"
        :diagram="currentDiagram"
        :diagram-type="currentDiagramType"
        @back-to-project="backToProject"
        @select-element="handleSelectElement"
      />
    </div>
    
    <ElementsPanel 
      v-if="currentView === 'diagram'"
      :diagram-type="currentDiagramType"
    />
    
    <PropertiesPanel
      v-if="currentView === 'diagram' && selectedElement"
      :element="selectedElement"
      @update-element="handleUpdateElement"
      @close="selectedElement = null"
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
    
    const handleUpdateElement = (updatedElement) => {
      selectedElement.value = updatedElement
    }
    
    return {
      currentView,
      currentProject,
      currentDiagram,
      currentDiagramType,
      selectedElement,
      projects,
      createProject,
      deleteProject,
      selectProject,
      selectDiagram,
      backToProject,
      handleSelectElement,
      handleUpdateElement
    }
  }
}
</script>