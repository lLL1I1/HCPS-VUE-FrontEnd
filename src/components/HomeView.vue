<template>
  <div class="home-view">
    <div class="welcome-section">
      <h1>需求建模工具</h1>
      <p>创建和管理您的需求建模项目</p>
      
      <div class="action-buttons">
        <button class="btn btn-primary btn-large" @click="createProject">
          创建新项目
        </button>
        <button class="btn btn-secondary btn-large">
          导入项目
        </button>
      </div>
    </div>
    
    <div class="recent-projects" v-if="recentProjects.length > 0">
      <h3>最近项目</h3>
      <div class="project-cards">
        <div 
          v-for="project in recentProjects" 
          :key="project.id"
          class="project-card"
          @click="$emit('select-project', project)"
        >
          <h4>{{ project.name }}</h4>
          <p>创建时间: {{ formatDate(project.createdAt) }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomeView',
  props: {
    projects: {
      type: Array,
      default: () => []
    }
  },
  emits: ['create-project', 'select-project'],
  methods: {
    createProject() {
      const projectName = prompt('请输入项目名称:', '新项目')
      if (projectName) {
        this.$emit('create-project', projectName)
      }
    },
    formatDate(date) {
      return new Date(date).toLocaleDateString('zh-CN')
    }
  },
  computed: {
    recentProjects() {
      return this.projects.slice(0, 3)
    }
  }
}
</script>

<style scoped>
.home-view {
  padding: 40px;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.welcome-section {
  text-align: center;
  margin-bottom: 40px;
}

.welcome-section h1 {
  font-size: 2.5rem;
  color: #2c3e50;
  margin-bottom: 10px;
}

.welcome-section p {
  font-size: 1.2rem;
  color: #7f8c8d;
  margin-bottom: 30px;
}

.action-buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
}

.btn-large {
  padding: 12px 24px;
  font-size: 1.1rem;
}

.btn-secondary {
  background-color: #95a5a6;
  color: white;
}

.btn-secondary:hover {
  background-color: #7f8c8d;
}

.recent-projects {
  width: 100%;
  max-width: 800px;
}

.recent-projects h3 {
  color: #2c3e50;
  margin-bottom: 20px;
  text-align: center;
}

.project-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.project-card {
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
}

.project-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.project-card h4 {
  color: #2c3e50;
  margin-bottom: 10px;
}

.project-card p {
  color: #7f8c8d;
  font-size: 0.9rem;
}
</style>