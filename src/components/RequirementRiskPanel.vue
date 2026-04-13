<template>
  <div class="requirement-risk-panel">
    <h3>{{ mode === 'requirement' ? '需求推导' : '风险分析' }}</h3>
    
    <!-- Mode Switcher -->
    <div class="mode-switcher">
      <button 
        :class="['mode-btn', { active: mode === 'requirement' }]"
        @click="switchMode('requirement')"
      >
        需求推导
      </button>
      <button 
        :class="['mode-btn', { active: mode === 'risk' }]"
        @click="switchMode('risk')"
      >
        风险分析
      </button>
    </div>
    
    <!-- Requirement Derivation Elements -->
    <div v-if="mode === 'requirement'" class="elements-section">
      <h4>推导元素</h4>
      <div 
        class="flow-box-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'flowBox', boxType: 'requirement', title: '需求', content: '' })"
      >
        <div class="flow-box-preview">
          <div class="flow-box-header">需求</div>
          <div class="flow-box-content">在此输入需求内容...</div>
        </div>
      </div>
      <div 
        class="flow-box-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'flowBox', boxType: 'function', title: '功能', content: '' })"
      >
        <div class="flow-box-preview">
          <div class="flow-box-header">功能</div>
          <div class="flow-box-content">在此输入功能描述...</div>
        </div>
      </div>
      <div 
        class="flow-box-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'flowBox', boxType: 'constraint', title: '约束', content: '' })"
      >
        <div class="flow-box-preview">
          <div class="flow-box-header">约束</div>
          <div class="flow-box-content">在此输入约束条件...</div>
        </div>
      </div>
      <div 
        class="arrow-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'stepArrow' })"
      >
        <div class="arrow-preview">
          <svg width="80" height="30">
            <path d="M5,15 Q40,-10 75,15" stroke="#2c3e50" stroke-width="2.5" fill="none" marker-end="url(#arrowhead-preview)" />
          </svg>
        </div>
        <span class="arrow-name">推导箭头</span>
      </div>
    </div>
    
    <!-- Risk Analysis Elements -->
    <div v-else-if="mode === 'risk'" class="elements-section">
      <h4>分析元素</h4>
      <div 
        class="flow-box-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'flowBox', boxType: 'process', title: '流程框', content: '' })"
      >
        <div class="flow-box-preview">
          <div class="flow-box-header">流程框</div>
          <div class="flow-box-content">输入流程步骤...</div>
        </div>
      </div>
      <div 
        class="flow-box-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'flowBox', boxType: 'threat', title: '威胁', content: '' })"
      >
        <div class="flow-box-preview">
          <div class="flow-box-header">威胁</div>
          <div class="flow-box-content">描述安全威胁...</div>
        </div>
      </div>
      <div 
        class="flow-box-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'flowBox', boxType: 'risk', title: '风险', content: '' })"
      >
        <div class="flow-box-preview">
          <div class="flow-box-header">风险</div>
          <div class="flow-box-content">描述风险等级和影响...</div>
        </div>
      </div>
      <div 
        class="flow-box-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'flowBox', boxType: 'mitigation', title: '防护措施', content: '' })"
      >
        <div class="flow-box-preview">
          <div class="flow-box-header">防护措施</div>
          <div class="flow-box-content">描述防护策略...</div>
        </div>
      </div>
      <div 
        class="arrow-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'stepArrow' })"
      >
        <div class="arrow-preview">
          <svg width="80" height="30">
            <path d="M5,15 Q40,-10 75,15" stroke="#2c3e50" stroke-width="2.5" fill="none" marker-end="url(#arrowhead-preview)" />
          </svg>
        </div>
        <span class="arrow-name">步骤箭头</span>
      </div>
    </div>
    
    <!-- Instructions -->
    <div class="instructions">
      <h4>使用说明</h4>
      <ul>
        <li>拖拽流程框到画布</li>
        <li>双击流程框编辑内容</li>
        <li>拖拽右下角调整框大小</li>
        <li>拖拽箭头元素创建步骤连接</li>
        <li>选中箭头可拖动位置</li>
      </ul>
    </div>
    
    <!-- Hidden SVG for preview arrowhead -->
    <svg style="position: absolute; width: 0; height: 0;">
      <defs>
        <marker id="arrowhead-preview" markerWidth="10" markerHeight="8" refX="8" refY="4" orient="auto">
          <path d="M0,0 L10,4 L0,8 L2,4 Z" fill="#2c3e50" />
        </marker>
      </defs>
    </svg>
  </div>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'RequirementRiskPanel',
  props: {
    diagramType: {
      type: String,
      required: true
    }
  },
  emits: ['switch-mode'],
  setup(props, { emit }) {
    const mode = ref('requirement')
    
    const switchMode = (newMode) => {
      mode.value = newMode
      emit('switch-mode', newMode)
    }
    
    const onDragStart = (event, elementData) => {
      event.dataTransfer.setData('application/json', JSON.stringify(elementData))
    }
    
    return {
      mode,
      switchMode,
      onDragStart
    }
  }
}
</script>

<style scoped>
.requirement-risk-panel {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.requirement-risk-panel h3 {
  color: #2c3e50;
  margin-bottom: 15px;
  border-bottom: 2px solid #bdc3c7;
  padding-bottom: 10px;
}

.mode-switcher {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.mode-btn {
  flex: 1;
  padding: 10px;
  border: 2px solid #bdc3c7;
  background: white;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  color: #7f8c8d;
  transition: all 0.2s;
}

.mode-btn:hover {
  border-color: #3498db;
  background: #f8f9fa;
}

.mode-btn.active {
  border-color: #3498db;
  background: #3498db;
  color: white;
}

.elements-section {
  margin-bottom: 25px;
}

.elements-section h4 {
  color: #34495e;
  margin-bottom: 10px;
  font-size: 1.1rem;
}

.flow-box-element {
  margin-bottom: 12px;
  cursor: pointer;
  transition: all 0.2s;
}

.flow-box-element:hover {
  transform: translateY(-2px);
}

.flow-box-preview {
  background: white;
  border: 2px solid #3498db;
  border-radius: 8px;
  overflow: hidden;
}

.flow-box-header {
  background: #3498db;
  color: white;
  padding: 6px 10px;
  font-weight: 600;
  font-size: 13px;
}

.flow-box-content {
  padding: 8px 10px;
  font-size: 12px;
  color: #7f8c8d;
  min-height: 30px;
}

.arrow-element {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  margin-bottom: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

.arrow-element:hover {
  border-color: #3498db;
  background: #f8f9fa;
}

.arrow-preview {
  flex-shrink: 0;
}

.arrow-name {
  font-size: 13px;
  font-weight: 500;
  color: #2c3e50;
}

.instructions {
  margin-top: auto;
  padding-top: 20px;
  border-top: 1px solid #bdc3c7;
}

.instructions h4 {
  color: #34495e;
  margin-bottom: 10px;
}

.instructions ul {
  list-style-type: none;
  padding-left: 0;
}

.instructions li {
  color: #7f8c8d;
  font-size: 0.9rem;
  margin-bottom: 5px;
  padding-left: 15px;
  position: relative;
}

.instructions li:before {
  content: '•';
  color: #3498db;
  position: absolute;
  left: 0;
}
</style>
