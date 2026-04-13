<template>
  <div class="elements-panel">
    <h3>建模元素</h3>
    
    <!-- Human Component Diagram Elements -->
    <div v-if="diagramType === 'human'" class="elements-section">
      <h4>实体元素</h4>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'human', name: 'Human' })"
        style="background-color: #e74c3c;"
      >
        Human（人型）
      </div>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'behavior', name: '行为', properties: '属性' })"
        style="background-color: #f39c12;"
      >
        行为属性层
      </div>
    </div>
    
    <!-- Human Component Diagram Relationships -->
    <div v-if="diagramType === 'human'" class="elements-section">
      <h4>关系元素</h4>
      <div 
        class="relationship-item"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'relationship', relationshipType: 'behavior-link', name: '行为连接' })"
      >
        <div class="relationship-line-preview">
          <svg width="80" height="20">
            <line x1="5" y1="10" x2="75" y2="10" stroke="#2c3e50" stroke-width="2" stroke-dasharray="8,4" />
          </svg>
        </div>
        <span class="relationship-name">行为连接</span>
      </div>
    </div>
    
    <!-- Physical Component Diagram Elements -->
    <div v-if="diagramType === 'physical'" class="elements-section">
      <h4>实体元素</h4>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'physical-system', name: '物理系统' })"
        style="background-color: transparent; border: 2px solid #2c3e50;"
      >
        物理系统
      </div>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'physical-component', name: '物理组件' })"
        style="background-color: #90ee90;"
      >
        物理组件
      </div>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'info-service', name: '信息服务' })"
        style="background-color: white; border: 1px solid #2c3e50;"
      >
        信息服务
      </div>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'process-entity', name: '过程实体', properties: [] })"
        style="background-color: #d3d3d3;"
      >
        过程实体
      </div>
    </div>
    
    <!-- Physical Component Diagram Relationships -->
    <div v-if="diagramType === 'physical'" class="elements-section">
      <h4>关系元素</h4>
      <div 
        class="relationship-item"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'relationship', relationshipType: 'system-process-link', name: '系统 - 过程连接' })"
      >
        <div class="relationship-line-preview">
          <svg width="80" height="20">
            <line x1="5" y1="10" x2="75" y2="10" stroke="#2c3e50" stroke-width="2" stroke-dasharray="8,4" />
          </svg>
        </div>
        <span class="relationship-name">系统 - 过程连接</span>
      </div>
      <div 
        class="relationship-item"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'relationship', relationshipType: 'internal-connection', name: '内部连接' })"
      >
        <div class="relationship-line-preview">
          <svg width="80" height="20">
            <line x1="5" y1="10" x2="75" y2="10" stroke="#2c3e50" stroke-width="2" marker-end="url(#arrowhead-preview)" />
          </svg>
        </div>
        <span class="relationship-name">内部连接</span>
      </div>
    </div>
    
    <!-- Other Diagram Elements -->
    <div v-if="diagramType !== 'human' && diagramType !== 'physical'" class="elements-section">
      <h4>实体元素</h4>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'human', name: 'Human' })"
        style="background-color: #e74c3c;"
      >
        Human
      </div>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'physical', name: 'Physical System' })"
        style="background-color: #f39c12;"
      >
        Physical System
      </div>
      <div 
        class="entity-element"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'entity', entityType: 'cyber', name: 'Cyber System' })"
        style="background-color: #3498db;"
      >
        Cyber System
      </div>
    </div>
    
    <!-- Relationship Elements -->
    <div class="elements-section">
      <h4>关系元素</h4>
      
      <!-- Entity Reference -->
      <div 
        class="relationship-item"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'relationship', relationshipType: 'entity-ref', name: 'Entity Ref' })"
      >
        <div class="relationship-line-preview">
          <svg width="80" height="20">
            <line x1="5" y1="10" x2="75" y2="10" stroke="#2c3e50" stroke-width="2" />
          </svg>
        </div>
        <span class="relationship-name">Entity Ref</span>
      </div>
      
      <!-- Sync Flow -->
      <div 
        class="relationship-item"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'relationship', relationshipType: 'sync-flow', name: '同步信息流' })"
      >
        <div class="relationship-line-preview">
          <svg width="80" height="20">
            <line x1="5" y1="10" x2="75" y2="10" stroke="#3498db" stroke-width="2" marker-end="url(#arrowhead)" />
          </svg>
        </div>
        <span class="relationship-name">同步信息流</span>
      </div>
      
      <!-- Async Flow -->
      <div 
        class="relationship-item"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'relationship', relationshipType: 'async-flow', name: '同时信息流' })"
      >
        <div class="relationship-line-preview">
          <svg width="80" height="20">
            <line x1="5" y1="10" x2="75" y2="10" stroke="#e67e22" stroke-width="2" marker-end="url(#arrowhead)" />
          </svg>
        </div>
        <span class="relationship-name">同时信息流</span>
      </div>
      
      <!-- Independent Flow -->
      <div 
        class="relationship-item"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'relationship', relationshipType: 'independent-flow', name: '独立信息流' })"
      >
        <div class="relationship-line-preview">
          <svg width="80" height="20">
            <line x1="5" y1="10" x2="75" y2="10" stroke="#3498db" stroke-width="2" stroke-dasharray="5,5" marker-end="url(#arrowhead)" />
          </svg>
        </div>
        <span class="relationship-name">独立信息流</span>
      </div>
      
      <!-- Support Flow -->
      <div 
        class="relationship-item"
        draggable="true"
        @dragstart="onDragStart($event, { type: 'relationship', relationshipType: 'support-flow', name: '支持信息流' })"
      >
        <div class="relationship-line-preview">
          <svg width="80" height="20">
            <line x1="5" y1="10" x2="75" y2="10" stroke="#e67e22" stroke-width="2" stroke-dasharray="5,5" marker-end="url(#arrowhead)" />
          </svg>
        </div>
        <span class="relationship-name">支持信息流</span>
      </div>
    </div>
    
    <!-- Instructions -->
    <div class="instructions">
      <h4>使用说明</h4>
      <ul>
        <li>拖拽实体元素到画布</li>
        <li>双击实体名称进行编辑</li>
        <li>拖拽右下角调整实体大小</li>
        <li>拖拽关系元素创建连接</li>
        <li>双击关系文本进行编辑</li>
      </ul>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'ElementsPanel',
  props: {
    diagramType: {
      type: String,
      required: true
    }
  },
  setup() {
    const onDragStart = (event, elementData) => {
      event.dataTransfer.setData('application/json', JSON.stringify(elementData))
    }
    
    return {
      onDragStart
    }
  }
}
</script>

<style scoped>
.elements-panel {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.elements-panel h3 {
  color: #2c3e50;
  margin-bottom: 20px;
  border-bottom: 2px solid #bdc3c7;
  padding-bottom: 10px;
}

.elements-section {
  margin-bottom: 25px;
}

.elements-section h4 {
  color: #34495e;
  margin-bottom: 10px;
  font-size: 1.1rem;
}

.entity-element {
  padding: 15px;
  margin-bottom: 10px;
  color: white;
  border-radius: 8px;
  text-align: center;
  cursor: pointer;
  transition: all 0.2s ease;
  user-select: none;
}

.entity-element:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.relationship-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 8px;
  margin-bottom: 6px;
  background: white;
  border-radius: 4px;
  border: 1px solid #ddd;
  cursor: pointer;
  transition: all 0.2s ease;
}

.relationship-item:hover {
  border-color: #3498db;
  background: #f8f9fa;
}

.relationship-line-preview {
  flex-shrink: 0;
  display: flex;
  align-items: center;
}

.relationship-name {
  font-size: 0.85rem;
  font-weight: 500;
  color: #2c3e50;
  white-space: nowrap;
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