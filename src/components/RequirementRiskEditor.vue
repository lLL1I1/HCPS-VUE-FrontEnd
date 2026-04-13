<template>
  <div class="requirement-risk-editor">
    <div class="editor-header">
      <button class="btn btn-secondary" @click="$emit('back-to-project')">
        ← 返回项目
      </button>
      <h3>{{ diagram.name }}</h3>
      <div class="editor-actions">
        <button class="btn btn-primary" @click="saveDiagram">保存</button>
        <button class="btn btn-danger" @click="deleteSelected" :disabled="!selectedElement">删除选中</button>
      </div>
    </div>
    
    <div 
      class="editor-canvas"
      ref="canvas"
      @drop="onDrop"
      @dragover.prevent
      @click="handleCanvasClick"
    >
      <!-- Flow Boxes -->
      <div
        v-for="box in diagram.flowBoxes"
        :key="box.id"
        :class="['flow-box', { 'flow-box-selected': selectedBoxId === box.id }]"
        :style="{ 
          left: box.x + 'px', 
          top: box.y + 'px',
          width: box.width + 'px',
          height: box.height + 'px'
        }"
        @mousedown="handleBoxMouseDown($event, box)"
        @dblclick="handleBoxDoubleClick(box)"
      >
        <div class="flow-box-header">{{ box.title }}</div>
        <textarea
          v-if="box.editing"
          class="flow-box-input"
          v-model="box.content"
          @blur="box.editing = false"
          @keyup.escape="box.editing = false"
          ref="boxInput"
        />
        <div v-else class="flow-box-content">{{ box.content }}</div>
        <div class="resize-handle" @mousedown.stop="startResize($event, box, 'se')"></div>
      </div>
      
      <!-- Step Arrows -->
      <svg class="arrows-layer">
        <defs>
          <marker id="arrowhead-step" markerWidth="10" markerHeight="8" refX="8" refY="4" orient="auto">
            <path d="M0,0 L10,4 L0,8 L2,4 Z" fill="#2c3e50" />
          </marker>
        </defs>
        
        <path
          v-for="arrow in diagram.stepArrows"
          :key="arrow.id"
          :d="getArrowPath(arrow)"
          :stroke="selectedArrowId === arrow.id ? '#e74c3c' : '#2c3e50'"
          :stroke-width="selectedArrowId === arrow.id ? 4 : 2.5"
          fill="none"
          marker-end="url(#arrowhead-step)"
          @click.stop="selectArrow(arrow, $event)"
          style="cursor: pointer;"
        />
        
        <!-- Control handles for arrows -->
        <g v-for="arrow in diagram.stepArrows" :key="arrow.id + '-ctrl'">
          <circle 
            v-show="selectedArrowId === arrow.id"
            :cx="(arrow.startX + arrow.endX) / 2" 
            :cy="(arrow.startY + arrow.endY) / 2 - 20" 
            r="8" 
            fill="#3498db" 
            stroke="#fff" 
            stroke-width="2" 
            style="cursor:move;" 
            @mousedown.stop="startDragArrow(arrow, $event)" 
          />
        </g>
      </svg>
    </div>
    
    <!-- Bottom Toolbar -->
    <div class="bottom-toolbar">
      <div class="toolbar-tabs">
        <button 
          :class="['toolbar-tab', { active: bottomView === 'properties' }]"
          @click="bottomView = 'properties'"
        >
          属性
        </button>
        <button 
          :class="['toolbar-tab', { active: bottomView === 'tools' }]"
          @click="bottomView = 'tools'"
        >
          {{ mode === 'requirement' ? '需求推导工具' : '安全分析工具' }}
        </button>
      </div>
      
      <div class="toolbar-content">
        <PropertiesPanel
          v-if="bottomView === 'properties' && selectedElement"
          :element="selectedElement"
          @update-element="handleUpdateElement"
          @close="bottomView = 'tools'"
        />
        <div v-else-if="bottomView === 'tools'" class="tools-panel">
          <div v-if="mode === 'requirement'" class="tools-content">
            <h4>需求推导工具</h4>
            <div class="tool-item">
              <label>推导模式:</label>
              <select v-model="requirementTool.mode">
                <option value="top-down">自顶向下</option>
                <option value="bottom-up">自底向上</option>
              </select>
            </div>
            <div class="tool-item">
              <label>推导类型:</label>
              <select v-model="requirementTool.type">
                <option value="functional">功能需求</option>
                <option value="non-functional">非功能需求</option>
                <option value="constraint">约束条件</option>
              </select>
            </div>
            <button class="btn btn-primary" @click="applyRequirementTool">应用推导</button>
          </div>
          <div v-else-if="mode === 'risk'" class="tools-content">
            <h4>安全分析工具</h4>
            <div class="tool-item">
              <label>分析方法:</label>
              <select v-model="riskTool.method">
                <option value="strid">STRIDE</option>
                <option value="dread">DREAD</option>
                <option value="fault-tree">故障树分析</option>
              </select>
            </div>
            <div class="tool-item">
              <label>风险等级:</label>
              <select v-model="riskTool.level">
                <option value="high">高</option>
                <option value="medium">中</option>
                <option value="low">低</option>
              </select>
            </div>
            <button class="btn btn-primary" @click="applyRiskTool">执行分析</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed } from 'vue'
import PropertiesPanel from './PropertiesPanel.vue'

export default {
  name: 'RequirementRiskEditor',
  components: {
    PropertiesPanel
  },
  props: {
    diagram: {
      type: Object,
      required: true
    },
    diagramType: {
      type: String,
      required: true
    }
  },
  emits: ['back-to-project', 'select-element', 'open-properties'],
  setup(props, { emit }) {
    const canvas = ref(null)
    const boxInput = ref(null)
    const selectedBoxId = ref(null)
    const selectedArrowId = ref(null)
    const selectedElement = ref(null)
    const bottomView = ref('tools')
    const mode = ref('requirement')
    
    const requirementTool = ref({
      mode: 'top-down',
      type: 'functional'
    })
    
    const riskTool = ref({
      method: 'strid',
      level: 'medium'
    })
    
    const isResizing = ref(false)
    const currentBox = ref(null)
    
    let draggingArrow = null
    let arrowDragStart = { x: 0, y: 0 }
    
    const getArrowPath = (arrow) => {
      const midX = (arrow.startX + arrow.endX) / 2
      const midY = (arrow.startY + arrow.endY) / 2 - 30
      return `M${arrow.startX},${arrow.startY} Q${midX},${midY} ${arrow.endX},${arrow.endY}`
    }
    
    const handleBoxMouseDown = (event, box) => {
      event.stopPropagation()
      selectedBoxId.value = box.id
      selectedElement.value = { type: 'flowBox', data: box }
      emit('select-element', selectedElement.value)
      
      if (!isResizing.value) {
        startDragBox(event, box)
      }
    }
    
    const handleBoxDoubleClick = (box) => {
      event.stopPropagation()
      box.editing = true
      selectedElement.value = { type: 'flowBox', data: box }
      emit('open-properties', selectedElement.value)
    }
    
    const startDragBox = (event, box) => {
      const offsetX = event.clientX - box.x
      const offsetY = event.clientY - box.y
      
      const onDrag = (event) => {
        box.x = event.clientX - offsetX
        box.y = event.clientY - offsetY
      }
      
      const stopDrag = () => {
        document.removeEventListener('mousemove', onDrag)
        document.removeEventListener('mouseup', stopDrag)
      }
      
      document.addEventListener('mousemove', onDrag)
      document.addEventListener('mouseup', stopDrag)
    }
    
    const startResize = (event, box, direction) => {
      event.stopPropagation()
      isResizing.value = true
      currentBox.value = box
      const startWidth = box.width
      const startHeight = box.height
      const startX = event.clientX
      const startY = event.clientY
      
      const onResize = (event) => {
        if (isResizing.value) {
          const deltaX = event.clientX - startX
          const deltaY = event.clientY - startY
          box.width = Math.max(150, startWidth + deltaX)
          box.height = Math.max(80, startHeight + deltaY)
        }
      }
      
      const stopResize = () => {
        isResizing.value = false
        currentBox.value = null
        document.removeEventListener('mousemove', onResize)
        document.removeEventListener('mouseup', stopResize)
      }
      
      document.addEventListener('mousemove', onResize)
      document.addEventListener('mouseup', stopResize)
    }
    
    const selectArrow = (arrow, event) => {
      event.stopPropagation()
      selectedArrowId.value = arrow.id
      selectedElement.value = { type: 'stepArrow', data: arrow }
      emit('select-element', selectedElement.value)
    }
    
    const startDragArrow = (arrow, event) => {
      event.stopPropagation()
      draggingArrow = arrow
      const rect = canvas.value.getBoundingClientRect()
      arrowDragStart = { x: event.clientX - rect.left, y: event.clientY - rect.top }
      
      document.addEventListener('mousemove', onDragArrow)
      document.addEventListener('mouseup', stopDragArrow)
    }
    
    const onDragArrow = (event) => {
      if (!draggingArrow) return
      const rect = canvas.value.getBoundingClientRect()
      const dx = (event.clientX - rect.left) - arrowDragStart.x
      const dy = (event.clientY - rect.top) - arrowDragStart.y
      draggingArrow.startX += dx
      draggingArrow.startY += dy
      draggingArrow.endX += dx
      draggingArrow.endY += dy
      arrowDragStart = { x: event.clientX - rect.left, y: event.clientY - rect.top }
    }
    
    const stopDragArrow = () => {
      draggingArrow = null
      document.removeEventListener('mousemove', onDragArrow)
      document.removeEventListener('mouseup', stopDragArrow)
    }
    
    const handleCanvasClick = (event) => {
      if (event.target === canvas.value || event.target.tagName === 'svg') {
        selectedBoxId.value = null
        selectedArrowId.value = null
        selectedElement.value = null
      }
    }
    
    const onDrop = (event) => {
      const data = event.dataTransfer.getData('application/json')
      if (data) {
        const elementData = JSON.parse(data)
        const rect = canvas.value.getBoundingClientRect()
        
        if (elementData.type === 'flowBox') {
          props.diagram.flowBoxes.push({
            id: Date.now(),
            type: elementData.boxType,
            title: elementData.title,
            content: elementData.content || '',
            x: event.clientX - rect.left - 100,
            y: event.clientY - rect.top - 50,
            width: 200,
            height: 100,
            editing: false
          })
        } else if (elementData.type === 'stepArrow') {
          props.diagram.stepArrows.push({
            id: Date.now(),
            startX: event.clientX - rect.left - 50,
            startY: event.clientY - rect.top,
            endX: event.clientX - rect.left + 50,
            endY: event.clientY - rect.top
          })
        }
      }
    }
    
    const handleUpdateElement = (updatedElement) => {
      selectedElement.value = updatedElement
      if (updatedElement.type === 'flowBox') {
        const box = props.diagram.flowBoxes.find(b => b.id === updatedElement.data.id)
        if (box) {
          Object.assign(box, updatedElement.data)
        }
      } else if (updatedElement.type === 'stepArrow') {
        const arrow = props.diagram.stepArrows.find(a => a.id === updatedElement.data.id)
        if (arrow) {
          Object.assign(arrow, updatedElement.data)
        }
      }
    }
    
    const applyRequirementTool = () => {
      console.log('应用需求推导工具:', requirementTool.value)
      alert('需求推导已应用')
    }
    
    const applyRiskTool = () => {
      console.log('执行安全分析:', riskTool.value)
      alert('安全分析已执行')
    }
    
    const deleteSelected = () => {
      if (selectedBoxId.value !== null) {
        const index = props.diagram.flowBoxes.findIndex(b => b.id === selectedBoxId.value)
        if (index !== -1) {
          props.diagram.flowBoxes.splice(index, 1)
        }
        selectedBoxId.value = null
        selectedElement.value = null
      } else if (selectedArrowId.value !== null) {
        const index = props.diagram.stepArrows.findIndex(a => a.id === selectedArrowId.value)
        if (index !== -1) {
          props.diagram.stepArrows.splice(index, 1)
        }
        selectedArrowId.value = null
        selectedElement.value = null
      }
    }
    
    const saveDiagram = () => {
      console.log('保存图表:', props.diagram)
      alert('图表已保存!')
    }
    
    const setMode = (newMode) => {
      mode.value = newMode
      bottomView.value = 'tools'
    }
    
    return {
      canvas,
      boxInput,
      selectedBoxId,
      selectedArrowId,
      selectedElement,
      bottomView,
      mode,
      requirementTool,
      riskTool,
      getArrowPath,
      handleBoxMouseDown,
      handleBoxDoubleClick,
      startResize,
      selectArrow,
      startDragArrow,
      handleCanvasClick,
      onDrop,
      handleUpdateElement,
      applyRequirementTool,
      applyRiskTool,
      deleteSelected,
      saveDiagram,
      setMode
    }
  }
}
</script>

<style scoped>
.requirement-risk-editor {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.editor-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  background-color: #ecf0f1;
  border-bottom: 1px solid #bdc3c7;
}

.editor-header h3 {
  color: #2c3e50;
  margin: 0;
}

.editor-actions {
  display: flex;
  gap: 10px;
}

.editor-canvas {
  flex: 1;
  position: relative;
  background: 
    linear-gradient(#e0e0e0 1px, transparent 1px),
    linear-gradient(90deg, #e0e0e0 1px, transparent 1px);
  background-size: 20px 20px;
  overflow: hidden;
}

.flow-box {
  position: absolute;
  background: white;
  border: 2px solid #3498db;
  border-radius: 8px;
  cursor: move;
  user-select: none;
  display: flex;
  flex-direction: column;
  min-width: 150px;
  min-height: 80px;
}

.flow-box-selected {
  border-color: #e74c3c;
  box-shadow: 0 0 0 3px rgba(231, 76, 60, 0.3);
}

.flow-box-header {
  background: #3498db;
  color: white;
  padding: 8px 12px;
  font-weight: 600;
  font-size: 14px;
  border-radius: 6px 6px 0 0;
}

.flow-box-content {
  flex: 1;
  padding: 10px;
  font-size: 13px;
  color: #2c3e50;
  overflow: hidden;
}

.flow-box-input {
  flex: 1;
  width: 100%;
  border: none;
  padding: 10px;
  font-size: 13px;
  resize: none;
  outline: none;
}

.resize-handle {
  position: absolute;
  right: 2px;
  bottom: 2px;
  width: 10px;
  height: 10px;
  background-color: #3498db;
  border: 1px solid white;
  cursor: nwse-resize;
  border-radius: 2px;
}

.arrows-layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 5;
}

.arrows-layer path {
  pointer-events: all;
}

.bottom-toolbar {
  background: white;
  border-top: 2px solid #3498db;
  min-height: 200px;
  max-height: 300px;
  display: flex;
  flex-direction: column;
}

.toolbar-tabs {
  display: flex;
  background: #ecf0f1;
  padding: 0;
}

.toolbar-tab {
  padding: 10px 20px;
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  color: #7f8c8d;
  border-bottom: 2px solid transparent;
  transition: all 0.2s;
}

.toolbar-tab:hover {
  background: #d5dbdb;
}

.toolbar-tab.active {
  background: white;
  color: #2c3e50;
  border-bottom-color: #3498db;
}

.toolbar-content {
  flex: 1;
  padding: 15px 20px;
  overflow-y: auto;
}

.tools-panel {
  height: 100%;
}

.tools-content h4 {
  margin: 0 0 15px 0;
  color: #2c3e50;
  font-size: 16px;
}

.tool-item {
  margin-bottom: 15px;
}

.tool-item label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 5px;
}

.tool-item select {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #bdc3c7;
  border-radius: 4px;
  font-size: 13px;
  background: white;
}

.tool-item select:focus {
  outline: none;
  border-color: #3498db;
}
</style>
