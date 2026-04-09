<template>
  <div class="diagram-editor">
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
      <!-- Entity Nodes -->
      <div
        v-for="entity in diagram.elements"
        :key="entity.id"
        class="entity-node draggable-element"
        :class="{ 'entity-selected': selectedEntityId === entity.id }"
        :style="{ 
          left: entity.x + 'px', 
          top: entity.y + 'px',
          width: entity.width + 'px',
          height: entity.height + 'px',
          backgroundColor: entityColors[entity.type]
        }"
        @mousedown="handleEntityMouseDown($event, entity)"
        @dblclick="editEntityName(entity)"
      >
        <span v-if="!entity.editing">{{ entity.name }}</span>
        <input 
          v-else
          type="text"
          v-model="entity.name"
          @blur="entity.editing = false"
          @keyup.enter="entity.editing = false"
          @keyup.escape="entity.editing = false"
          ref="entityInput"
        />
        
        <!-- Resize handles -->
        <div class="resize-handle" @mousedown.stop="startResize($event, entity, 'se')"></div>
      </div>
      
      <!-- Relationship Lines -->
      <svg class="relationships-layer">
        <defs>
          <marker id="arrowhead-sync-flow" markerWidth="8" markerHeight="6" refX="6" refY="3" orient="auto">
            <line x1="1" y1="1" x2="6" y2="3" stroke="#3498db" stroke-width="1.5" />
            <line x1="1" y1="5" x2="6" y2="3" stroke="#3498db" stroke-width="1.5" />
          </marker>
          <marker id="arrowhead-async-flow" markerWidth="8" markerHeight="6" refX="6" refY="3" orient="auto">
            <line x1="1" y1="1" x2="6" y2="3" stroke="#e67e22" stroke-width="1.5" />
            <line x1="1" y1="5" x2="6" y2="3" stroke="#e67e22" stroke-width="1.5" />
          </marker>
          <marker id="arrowhead-independent-flow" markerWidth="8" markerHeight="6" refX="6" refY="3" orient="auto">
            <line x1="1" y1="1" x2="6" y2="3" stroke="#3498db" stroke-width="1.5" />
            <line x1="1" y1="5" x2="6" y2="3" stroke="#3498db" stroke-width="1.5" />
          </marker>
          <marker id="arrowhead-support-flow" markerWidth="8" markerHeight="6" refX="6" refY="3" orient="auto">
            <line x1="1" y1="1" x2="6" y2="3" stroke="#e67e22" stroke-width="1.5" />
            <line x1="1" y1="5" x2="6" y2="3" stroke="#e67e22" stroke-width="1.5" />
          </marker>
        </defs>
        
        <line
          v-for="relationship in diagram.relationships"
          :key="relationship.id"
          :x1="relationship.startX"
          :y1="relationship.startY"
          :x2="relationship.endX"
          :y2="relationship.endY"
          :stroke="relationshipColors[relationship.type]"
          :stroke-width="selectedRelationshipId === relationship.id ? 4 : 2"
          :stroke-dasharray="relationship.type === 'independent-flow' || relationship.type === 'support-flow' ? '5,5' : ''"
          :marker-end="relationship.type === 'entity-ref' ? '' : 'url(#arrowhead-' + relationship.type + ')'"
          @click.stop="selectRelationship(relationship, $event)"
          style="vector-effect: non-scaling-stroke;"
        />
        
        <!-- Relationship Text Labels -->
        <foreignObject
          v-for="relationship in diagram.relationships"
          :key="relationship.id + '-text'"
          :x="(relationship.startX + relationship.endX) / 2 - 50"
          :y="(relationship.startY + relationship.endY) / 2 - 25"
          width="100"
          height="20"
        >
          <input
            type="text"
            v-model="relationship.label"
            class="relationship-text"
            :placeholder="relationshipLabels[relationship.type]"
            @dblclick.stop="$event.target.select()"
            @mousedown.stop
          />
        </foreignObject>
      </svg>
    </div>
  </div>
</template>

<script>
import { ref, nextTick } from 'vue'

export default {
  name: 'DiagramEditor',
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
  emits: ['back-to-project'],
  setup(props) {
    const canvas = ref(null)
    const entityInput = ref(null)
    const isDragging = ref(false)
    const isResizing = ref(false)
    const isCreatingRelationship = ref(false)
    const dragOffset = ref({ x: 0, y: 0 })
    const currentEntity = ref(null)
    const currentRelationship = ref(null)
    const currentRelationshipData = ref(null)
    const selectedEntities = ref([])
    const selectedElement = ref(null)
    const selectedEntityId = ref(null)
    const selectedRelationshipId = ref(null)
    
    const entityColors = {
      'human': '#e74c3c',
      'physical': '#f39c12',
      'cyber': '#3498db'
    }
    
    const relationshipColors = {
      'entity-ref': '#2c3e50',
      'sync-flow': '#3498db',
      'async-flow': '#e67e22',
      'independent-flow': '#3498db',
      'support-flow': '#e67e22'
    }
    
    const relationshipLabels = {
      'entity-ref': '关联关系',
      'sync-flow': '同步信息流',
      'async-flow': '同时信息流',
      'independent-flow': '独立信息流',
      'support-flow': '支持信息流'
    }
    
    const handleEntityMouseDown = (event, entity) => {
      event.stopPropagation()
      console.log('=== mousedown 实体 ===')
      console.log('实体:', entity)
      console.log('当前选中ID:', selectedEntityId.value)
      
      // 设置选中状态
      selectedEntityId.value = entity.id
      selectedElement.value = { type: 'entity', data: entity }
      
      console.log('设置后选中ID:', selectedEntityId.value)
      
      if (isCreatingRelationship.value) {
        selectEntityForRelationship(entity)
      } else {
        startDrag(event, entity)
      }
    }
    
    const startDrag = (event, entity) => {
      isDragging.value = true
      currentEntity.value = entity
      dragOffset.value = {
        x: event.clientX - entity.x,
        y: event.clientY - entity.y
      }
      
      document.addEventListener('mousemove', onDrag)
      document.addEventListener('mouseup', stopDrag)
    }
    
    const onDrag = (event) => {
      if (isDragging.value && currentEntity.value) {
        currentEntity.value.x = event.clientX - dragOffset.value.x
        currentEntity.value.y = event.clientY - dragOffset.value.y
        updateRelationships()
      }
    }
    
    const stopDrag = () => {
      isDragging.value = false
      currentEntity.value = null
      document.removeEventListener('mousemove', onDrag)
      document.removeEventListener('mouseup', stopDrag)
    }
    
    const startResize = (event, entity, direction) => {
      event.stopPropagation()
      isResizing.value = true
      currentEntity.value = entity
      const startWidth = entity.width
      const startHeight = entity.height
      const startX = event.clientX
      const startY = event.clientY
      
      const onResize = (event) => {
        if (isResizing.value) {
          const deltaX = event.clientX - startX
          const deltaY = event.clientY - startY
          
          entity.width = Math.max(80, startWidth + deltaX)
          entity.height = Math.max(40, startHeight + deltaY)
        }
      }
      
      const stopResize = () => {
        isResizing.value = false
        currentEntity.value = null
        document.removeEventListener('mousemove', onResize)
        document.removeEventListener('mouseup', stopResize)
      }
      
      document.addEventListener('mousemove', onResize)
      document.addEventListener('mouseup', stopResize)
    }
    
    const editEntityName = async (entity) => {
      entity.editing = true
      await nextTick()
      if (entityInput.value) {
        entityInput.value.focus()
        entityInput.value.select()
      }
    }
    
    const onDrop = (event) => {
      const data = event.dataTransfer.getData('application/json')
      if (data) {
        const elementData = JSON.parse(data)
        const rect = canvas.value.getBoundingClientRect()
        
        if (elementData.type === 'entity') {
          props.diagram.elements.push({
            id: Date.now(),
            type: elementData.entityType,
            name: elementData.name,
            x: event.clientX - rect.left - 60,
            y: event.clientY - rect.top - 30,
            width: 120,
            height: 60,
            editing: false
          })
        } else if (elementData.type === 'relationship') {
          if (elementData.relationshipType === 'entity-ref') {
            alert(`请先选择两个实体来创建${elementData.name}关系。先点击第一个实体，再点击第二个实体。`)
            startCreatingRelationship(elementData)
          } else {
            createInformationFlow(event, elementData)
          }
        }
      }
    }
    
    const startCreatingRelationship = (relationshipData) => {
      isCreatingRelationship.value = true
      currentRelationshipData.value = relationshipData
      selectedEntities.value = []
    }
    
    const selectEntityForRelationship = (entity) => {
      if (isCreatingRelationship.value) {
        selectedEntities.value.push(entity)
        
        if (selectedEntities.value.length === 2) {
          const [startEntity, endEntity] = selectedEntities.value
          const relationshipName = currentRelationshipData.value.name
          
          const startPoint = calculateConnectionPoint(startEntity, endEntity, 'start')
          const endPoint = calculateConnectionPoint(endEntity, startEntity, 'end')
          
          props.diagram.relationships.push({
            id: Date.now(),
            type: currentRelationshipData.value.relationshipType,
            label: currentRelationshipData.value.name,
            startEntityId: startEntity.id,
            endEntityId: endEntity.id,
            startX: startPoint.x,
            startY: startPoint.y,
            endX: endPoint.x,
            endY: endPoint.y
          })
          
          isCreatingRelationship.value = false
          currentRelationshipData.value = null
          selectedEntities.value = []
          
          alert(`已创建${relationshipName}关系`)
        } else if (selectedEntities.value.length === 1) {
          alert(`已选择第一个实体，请点击第二个实体`)
        }
      }
    }
    
    const createInformationFlow = (event, elementData) => {
      const rect = canvas.value.getBoundingClientRect()
      const x = event.clientX - rect.left
      const y = event.clientY - rect.top
      
      props.diagram.relationships.push({
        id: Date.now(),
        type: elementData.relationshipType,
        label: elementData.name,
        startEntityId: null,
        endEntityId: null,
        startX: x - 50,
        startY: y,
        endX: x + 50,
        endY: y
      })
    }
    
    const calculateConnectionPoint = (entity, targetEntity, position) => {
      const entityCenterX = entity.x + entity.width / 2
      const entityCenterY = entity.y + entity.height / 2
      const targetCenterX = targetEntity.x + targetEntity.width / 2
      const targetCenterY = targetEntity.y + targetEntity.height / 2
      
      const dx = targetCenterX - entityCenterX
      const dy = targetCenterY - entityCenterY
      
      const angle = Math.atan2(dy, dx)
      
      const halfWidth = entity.width / 2
      const halfHeight = entity.height / 2
      
      let edgeX, edgeY
      
      if (Math.abs(dx) > Math.abs(dy)) {
        edgeX = dx > 0 ? entity.x + entity.width : entity.x
        edgeY = entityCenterY + halfHeight * Math.tan(angle) * (dx > 0 ? 1 : -1)
      } else {
        edgeY = dy > 0 ? entity.y + entity.height : entity.y
        edgeX = entityCenterX + halfWidth * Math.tan(Math.PI/2 - angle) * (dy > 0 ? 1 : -1)
      }
      
      return { x: edgeX, y: edgeY }
    }
    
    const updateRelationships = () => {
      props.diagram.relationships.forEach(relationship => {
        const startEntity = props.diagram.elements.find(e => e.id === relationship.startEntityId)
        const endEntity = props.diagram.elements.find(e => e.id === relationship.endEntityId)
        
        if (startEntity && endEntity) {
          const startPoint = calculateConnectionPoint(startEntity, endEntity, 'start')
          const endPoint = calculateConnectionPoint(endEntity, startEntity, 'end')
          relationship.startX = startPoint.x
          relationship.startY = startPoint.y
          relationship.endX = endPoint.x
          relationship.endY = endPoint.y
        }
      })
    }
    
    const selectRelationship = (relationship, event) => {
      if (event) {
        event.stopPropagation()
      }
      console.log('选中关系:', relationship)
      selectedRelationshipId.value = relationship.id
      currentRelationship.value = relationship
      selectedElement.value = { type: 'relationship', data: relationship }
    }
    
    const handleCanvasClick = (event) => {
      // 只有点击空白区域时才取消选中
      if (event.target === canvas.value || event.target.tagName === 'svg') {
        deselectAll()
      }
    }
    
    const deselectAll = () => {
      currentRelationship.value = null
      selectedElement.value = null
      selectedEntityId.value = null
      selectedRelationshipId.value = null
    }
    
    const deleteSelected = () => {
      if (selectedEntityId.value !== null) {
        // 删除选中的实体
        const index = props.diagram.elements.findIndex(e => e.id === selectedEntityId.value)
        if (index !== -1) {
          const entityId = selectedEntityId.value
          props.diagram.elements.splice(index, 1)
          // 删除与该实体相关的关系
          props.diagram.relationships = props.diagram.relationships.filter(r => 
            r.startEntityId !== entityId && r.endEntityId !== entityId
          )
        }
        deselectAll()
      } else if (selectedRelationshipId.value !== null) {
        // 删除选中的关系
        const index = props.diagram.relationships.findIndex(r => r.id === selectedRelationshipId.value)
        if (index !== -1) {
          props.diagram.relationships.splice(index, 1)
        }
        deselectAll()
      }
    }
    
    const saveDiagram = () => {
      console.log('保存图表:', props.diagram)
      alert('图表已保存!')
    }
    
    const clearCanvas = () => {
      if (confirm('确定要清空画布吗？')) {
        props.diagram.elements = []
        props.diagram.relationships = []
        selectedElement.value = null
      }
    }
    
    return {
      canvas,
      entityInput,
      entityColors,
      relationshipColors,
      relationshipLabels,
      handleEntityMouseDown,
      startResize,
      editEntityName,
      onDrop,
      selectRelationship,
      handleCanvasClick,
      deselectAll,
      saveDiagram,
      clearCanvas,
      deleteSelected,
      selectedElement,
      selectedEntityId,
      selectedRelationshipId
    }
  }
}
</script>

<style scoped>
.diagram-editor {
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

.entity-node {
  position: absolute;
  cursor: move;
  user-select: none;
  width: 120px;
  height: 60px;
  color: white;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 10px;
  transition: all 0.2s;
  z-index: 10;
}

.entity-selected {
  box-shadow: 0 0 0 4px #f1c40f, 0 4px 12px rgba(0,0,0,0.3);
  outline: 4px solid #f1c40f;
  outline-offset: 2px;
  transform: scale(1.02);
}

.relationships-layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: all;
  z-index: 1;
}

.relationships-layer line {
  pointer-events: all;
  cursor: pointer;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.resize-handle {
  position: absolute;
  right: 2px;
  bottom: 2px;
  width: 8px;
  height: 8px;
  background-color: rgba(255, 255, 255, 0.8);
  border: 1px solid #2c3e50;
  cursor: nwse-resize;
}

.entity-node input {
  width: 100%;
  border: none;
  background: transparent;
  color: white;
  text-align: center;
  font-size: inherit;
  outline: none;
}

.relationship-text {
  width: 100%;
  background: transparent;
  border: none;
  text-align: left;
  font-size: 12px;
  color: #2c3e50;
  pointer-events: auto;
  outline: none;
  padding: 0 4px;
}

.relationship-text:focus {
  background: rgba(255, 255, 255, 0.9);
  border: 1px dashed #3498db;
  border-radius: 2px;
}

.relationship-text::placeholder {
  color: #aaa;
  font-size: 11px;
}
</style>