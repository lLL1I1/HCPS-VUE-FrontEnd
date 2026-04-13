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
        :class="['entity-node', 'draggable-element', 'entity-' + entity.type, { 'entity-selected': selectedEntityId === entity.id }]"
        :style="{ 
          left: entity.x + 'px', 
          top: entity.y + 'px',
          width: entity.width + 'px',
          height: entity.height + 'px'
        }"
        @mousedown="handleEntityMouseDown($event, entity)"
        @dblclick="handleEntityDoubleClick(entity)"
      >
        <!-- Human - 人型图符 -->
        <template v-if="entity.type === 'human'">
          <svg class="human-icon" viewBox="0 0 60 80">
            <circle cx="30" cy="12" r="10" fill="white" stroke="white" stroke-width="2"/>
            <line x1="30" y1="22" x2="30" y2="50" stroke="white" stroke-width="2.5" stroke-linecap="round"/>
            <line x1="10" y1="35" x2="50" y2="35" stroke="white" stroke-width="2.5" stroke-linecap="round"/>
            <line x1="30" y1="50" x2="15" y2="75" stroke="white" stroke-width="2.5" stroke-linecap="round"/>
            <line x1="30" y1="50" x2="45" y2="75" stroke="white" stroke-width="2.5" stroke-linecap="round"/>
          </svg>
          <span class="entity-name" v-if="!entity.editing">{{ entity.name }}</span>
        </template>
        
        <!-- Cyber - 粉色圆角矩形，带菱形符号 -->
        <template v-else-if="entity.type === 'cyber'">
          <div class="entity-content">
            <span class="diamond-symbol">◆</span>
            <span class="entity-name" v-if="!entity.editing">{{ entity.name }}</span>
          </div>
        </template>
        
        <!-- Physical - 绿色圆角矩形，带菱形符号 -->
        <template v-else-if="entity.type === 'physical'">
          <div class="entity-content">
            <span class="diamond-symbol">◇</span>
            <span class="entity-name" v-if="!entity.editing">{{ entity.name }}</span>
          </div>
        </template>
        
        <!-- Behavior - 行为属性层，矩形框内有一条线分隔名称和属性 -->
        <template v-else-if="entity.type === 'behavior'">
          <div class="behavior-content">
            <div 
              v-if="!entity.editingName"
              class="behavior-name"
              @dblclick.stop="editBehaviorField('name', entity)"
            >
              {{ entity.name }}
            </div>
            <input
              v-if="entity.editingName"
              class="behavior-input"
              type="text"
              v-model="entity.name"
              @blur="entity.editingName = false"
              @keyup.enter="entity.editingName = false"
              @keyup.escape="entity.editingName = false"
              ref="behaviorNameInput"
            />
            <div 
              v-if="!entity.editingProperties"
              class="behavior-properties"
              @dblclick.stop="editBehaviorField('properties', entity)"
            >
              {{ entity.properties || '属性' }}
            </div>
            <input
              v-if="entity.editingProperties"
              class="behavior-input"
              type="text"
              v-model="entity.properties"
              @blur="entity.editingProperties = false"
              @keyup.enter="entity.editingProperties = false"
              @keyup.escape="entity.editingProperties = false"
              ref="behaviorPropertiesInput"
            />
            <div class="behavior-separator"></div>
          </div>
        </template>
        
        <!-- Physical System - 物理系统，大矩形框容器 -->
        <template v-else-if="entity.type === 'physical-system'">
          <div class="physical-system-content">
            <div class="physical-system-header">
              <span class="diamond-symbol">◇</span>
              <span class="entity-name">{{ entity.name }}</span>
            </div>
          </div>
          <div class="physical-system-container" :style="{ width: entity.width + 'px', height: (entity.height - 40) + 'px' }">
            <!-- Render child elements inside physical system -->
            <div
              v-for="child in getChildElements(entity.id)"
              :key="child.id"
              :class="['entity-node', 'draggable-element', 'entity-' + child.type, { 'entity-selected': selectedEntityId === child.id }]"
              :style="{ 
                left: child.x + 'px', 
                top: child.y + 'px',
                width: child.width + 'px',
                height: child.height + 'px'
              }"
              @mousedown="handleEntityMouseDown($event, child)"
              @dblclick="handleEntityDoubleClick(child)"
            >
              <!-- Physical Component -->
              <template v-if="child.type === 'physical-component'">
                <div class="entity-content">
                  <span class="diamond-symbol">◇</span>
                  <span class="entity-name" v-if="!child.editing">{{ child.name }}</span>
                  <input 
                    v-if="child.editing"
                    class="entity-input"
                    type="text"
                    v-model="child.name"
                    @blur="child.editing = false"
                    @keyup.enter="child.editing = false"
                    @keyup.escape="child.editing = false"
                  />
                </div>
              </template>
              <!-- Info Service - Triangle -->
              <template v-else-if="child.type === 'info-service'">
                <svg class="triangle-icon" viewBox="0 0 60 60">
                  <polygon points="30,5 55,55 5,55" fill="white" stroke="white" stroke-width="1"/>
                </svg>
                <span class="entity-name triangle-name" v-if="!child.editing">{{ child.name }}</span>
                <input 
                  v-if="child.editing"
                  class="entity-input triangle-input"
                  type="text"
                  v-model="child.name"
                  @blur="child.editing = false"
                  @keyup.enter="child.editing = false"
                  @keyup.escape="child.editing = false"
                />
              </template>
            </div>
          </div>
          <input 
            v-if="entity.editing"
            class="system-name-input"
            type="text"
            v-model="entity.name"
            @blur="entity.editing = false"
            @keyup.enter="entity.editing = false"
            @keyup.escape="entity.editing = false"
          />
        </template>
        
        <!-- Process Entity - 过程实体，浅灰色矩形，分隔名称和属性 -->
        <template v-else-if="entity.type === 'process-entity'">
          <div class="process-entity-content">
            <div class="process-entity-name">{{ entity.name }}</div>
            <div class="process-entity-separator"></div>
            <div class="process-entity-properties">
              <div v-for="(prop, index) in (entity.properties || [])" :key="index" class="property-item">
                <span class="property-diamond" :class="prop.type === 'static' ? 'static' : 'dynamic'">◇</span>
                <span class="property-text">{{ prop.name }}</span>
              </div>
            </div>
          </div>
          <div class="resize-handle" @mousedown.stop="startResize($event, entity, 'se')"></div>
        </template>
        
        <input 
          v-if="entity.editing && entity.type !== 'behavior' && entity.type !== 'physical-system'"
          class="entity-input"
          type="text"
          v-model="entity.name"
          @blur="entity.editing = false"
          @keyup.enter="entity.editing = false"
          @keyup.escape="entity.editing = false"
          ref="entityInput"
        />
        
        <!-- Resize handles (not for physical-system as it has special handling) -->
        <div v-if="entity.type !== 'physical-system' && entity.type !== 'process-entity'" class="resize-handle" @mousedown.stop="startResize($event, entity, 'se')"></div>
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
          <marker id="arrowhead-internal-connection" markerWidth="10" markerHeight="8" refX="8" refY="4" orient="auto">
            <path d="M0,0 L10,4 L0,8 L2,4 Z" fill="#2c3e50" />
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
          :stroke-dasharray="getDashArray(relationship.type)"
          :marker-end="getMarkerEnd(relationship.type)"
          @click.stop="selectRelationship(relationship, $event)"
          @dblclick.stop="handleRelationshipDoubleClick(relationship)"
          style="vector-effect: non-scaling-stroke;"
        />
        
        <!-- Control Handles for Information Flows (only show when selected) -->
        <template v-for="relationship in diagram.relationships" :key="relationship.id + '-ctrl'">
          <g v-show="relationship.type !== 'entity-ref' && selectedRelationshipId === relationship.id">
            <circle :cx="(relationship.startX + relationship.endX) / 2" :cy="(relationship.startY + relationship.endY) / 2" r="8" fill="#3498db" stroke="#fff" stroke-width="2" style="cursor:move;" @mousedown.stop="startDragRelationship(relationship, $event)" />
            <circle :cx="relationship.endX" :cy="relationship.endY" r="8" fill="#e74c3c" stroke="#fff" stroke-width="2" style="cursor:crosshair;" @mousedown.stop="startRotateRelationship(relationship, $event)" />
          </g>
        </template>
        
        <!-- Relationship Text Labels - Hide for Entity Ref -->
        <g
          v-for="relationship in diagram.relationships"
          :key="relationship.id + '-text'"
          v-show="relationship.type !== 'entity-ref'"
        >
          <foreignObject
            :x="(relationship.startX + relationship.endX) / 2 - 50"
            :y="(relationship.startY + relationship.endY) / 2 + (relationship.textOffsetY || -25)"
            width="100"
            height="50"
            :style="{ pointerEvents: (relationship.textOffsetY || -25) < 0 ? 'none' : 'auto' }"
          >
            <div
              class="relationship-text-container"
              :style="{ transform: `rotate(${getTextAngle(relationship)}deg)`, transformOrigin: 'center center' }"
            >
              <input
                type="text"
                v-model="relationship.label"
                class="relationship-text"
                :placeholder="relationshipLabels[relationship.type]"
                @mousedown.stop="startDragText(relationship, $event)"
                @dblclick.stop="$event.target.select()"
              />
            </div>
          </foreignObject>
        </g>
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
  emits: ['back-to-project', 'select-element', 'open-properties'],
  setup(props, { emit }) {
    const canvas = ref(null)
    const entityInput = ref(null)
    const behaviorNameInput = ref(null)
    const behaviorPropertiesInput = ref(null)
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
      'support-flow': '#e67e22',
      'behavior-link': '#2c3e50',
      'system-process-link': '#2c3e50',
      'internal-connection': '#2c3e50'
    }
    
    const relationshipLabels = {
      'entity-ref': '关联关系',
      'sync-flow': '同步信息流',
      'async-flow': '同时信息流',
      'independent-flow': '独立信息流',
      'support-flow': '支持信息流',
      'behavior-link': '行为连接',
      'system-process-link': '系统 - 过程连接',
      'internal-connection': '内部连接'
    }
    
    const handleEntityMouseDown = (event, entity) => {
      event.stopPropagation()
      console.log('=== mousedown 实体 ===')
      console.log('实体:', entity)
      console.log('当前选中ID:', selectedEntityId.value)
      
      // 设置选中状态
      selectedEntityId.value = entity.id
      selectedElement.value = { type: 'entity', data: entity }
      emit('select-element', selectedElement.value)
      
      console.log('设置后选中ID:', selectedEntityId.value)
      
      if (isCreatingRelationship.value) {
        selectEntityForRelationship(entity)
      } else {
        startDrag(event, entity)
      }
    }
    
    const handleEntityDoubleClick = (entity) => {
      event.stopPropagation()
      if (entity.type === 'behavior') {
        editBehaviorField('name', entity)
      } else {
        selectedElement.value = { type: 'entity', data: entity }
        emit('open-properties', selectedElement.value)
      }
    }
    
    const editBehaviorField = (field, entity) => {
      if (field === 'name') {
        entity.editingName = true
        entity.editingProperties = false
      } else if (field === 'properties') {
        entity.editingProperties = true
        entity.editingName = false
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
    
    let draggingRel = null
    let rotatingRel = null
    let draggingTextRel = null
    let textDragStartY = 0
    let relDragStart = { x: 0, y: 0 }
    
    const startDragRelationship = (relationship, event) => {
      event.stopPropagation()
      draggingRel = relationship
      const rect = canvas.value.getBoundingClientRect()
      relDragStart = { x: event.clientX - rect.left, y: event.clientY - rect.top }
      document.addEventListener('mousemove', onDragRelationship)
      document.addEventListener('mouseup', stopDragRelationship)
    }
    
    const onDragRelationship = (event) => {
      if (!draggingRel) return
      const rect = canvas.value.getBoundingClientRect()
      const dx = (event.clientX - rect.left) - relDragStart.x
      const dy = (event.clientY - rect.top) - relDragStart.y
      draggingRel.startX += dx
      draggingRel.startY += dy
      draggingRel.endX += dx
      draggingRel.endY += dy
      relDragStart = { x: event.clientX - rect.left, y: event.clientY - rect.top }
    }
    
    const stopDragRelationship = () => {
      draggingRel = null
      document.removeEventListener('mousemove', onDragRelationship)
      document.removeEventListener('mouseup', stopDragRelationship)
    }
    
    const startDragText = (relationship, event) => {
      event.stopPropagation()
      draggingTextRel = relationship
      textDragStartY = event.clientY - (relationship.textOffsetY || -25)
      document.addEventListener('mousemove', onDragText)
      document.addEventListener('mouseup', stopDragText)
    }
    
    const onDragText = (event) => {
      if (!draggingTextRel) return
      const newOffsetY = event.clientY - textDragStartY
      draggingTextRel.textOffsetY = newOffsetY
    }
    
    const stopDragText = () => {
      draggingTextRel = null
      document.removeEventListener('mousemove', onDragText)
      document.removeEventListener('mouseup', stopDragText)
    }
    
    const startRotateRelationship = (relationship, event) => {
      event.stopPropagation()
      rotatingRel = relationship
      document.addEventListener('mousemove', onRotateRelationship)
      document.addEventListener('mouseup', stopRotateRelationship)
    }
    
    const onRotateRelationship = (event) => {
      if (!rotatingRel) return
      const rect = canvas.value.getBoundingClientRect()
      const mx = event.clientX - rect.left
      const my = event.clientY - rect.top
      const cx = rotatingRel.startX
      const cy = rotatingRel.startY
      const len = Math.sqrt((rotatingRel.endX - cx) ** 2 + (rotatingRel.endY - cy) ** 2)
      const angle = Math.atan2(my - cy, mx - cx)
      rotatingRel.endX = cx + len * Math.cos(angle)
      rotatingRel.endY = cy + len * Math.sin(angle)
    }
    
    const stopRotateRelationship = () => {
      rotatingRel = null
      document.removeEventListener('mousemove', onRotateRelationship)
      document.removeEventListener('mouseup', stopRotateRelationship)
    }
    
    const getChildElements = (parentId) => {
      return props.diagram.elements.filter(e => e.parentId === parentId)
    }
    
    const getTextAngle = (relationship) => {
      const dx = relationship.endX - relationship.startX
      const dy = relationship.endY - relationship.startY
      let angle = Math.atan2(dy, dx) * 180 / Math.PI
      if (angle > 90 || angle < -90) {
        angle += 180
      }
      return angle
    }
    
    const getDashArray = (type) => {
      if (type === 'independent-flow' || type === 'support-flow') {
        return '5,5'
      }
      if (type === 'behavior-link') {
        return '8,4'
      }
      if (type === 'system-process-link') {
        return '8,4'
      }
      return ''
    }
    
    const getMarkerEnd = (type) => {
      if (type === 'entity-ref' || type === 'behavior-link' || type === 'system-process-link') {
        return ''
      }
      return 'url(#arrowhead-' + type + ')'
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
        const x = event.clientX - rect.left
        const y = event.clientY - rect.top
        
        if (elementData.type === 'entity') {
          const isBehavior = elementData.entityType === 'behavior'
          const isPhysicalSystem = elementData.entityType === 'physical-system'
          const isPhysicalComponent = elementData.entityType === 'physical-component'
          const isInfoService = elementData.entityType === 'info-service'
          const isProcessEntity = elementData.entityType === 'process-entity'
          
          // 检查是否拖到物理系统内部
          let parentId = null
          let relativeX = x
          let relativeY = y
          
          if (props.diagramType === 'physical') {
            // 查找鼠标位置下的物理系统
            const targetSystem = props.diagram.elements.find(e => 
              e.type === 'physical-system' &&
              x >= e.x && x <= e.x + e.width &&
              y >= e.y && y <= e.y + e.height
            )
            
            // 物理组件和信息服务必须在物理系统内部
            if (isPhysicalComponent || isInfoService) {
              if (targetSystem) {
                parentId = targetSystem.id
                relativeX = x - targetSystem.x
                relativeY = y - targetSystem.y
              } else {
                alert('请将物理组件和信息服务拖拽到物理系统内部')
                return
              }
            }
            
            // 过程实体必须在物理系统外部
            if (isProcessEntity && targetSystem) {
              alert('请将过程实体拖拽到物理系统外部')
              return
            }
          }
          
          const newEntity = {
            id: Date.now(),
            type: elementData.entityType,
            name: elementData.name,
            properties: elementData.properties || [],
            x: isPhysicalSystem ? x - 150 : (parentId ? relativeX - 60 : x - 60),
            y: isPhysicalSystem ? y - 40 : (parentId ? relativeY - 30 : y - 30),
            width: isPhysicalSystem ? 400 : (isProcessEntity ? 180 : 120),
            height: isPhysicalSystem ? 300 : (isProcessEntity ? 200 : 60),
            editing: false,
            parentId: parentId
          }
          
          props.diagram.elements.push(newEntity)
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
        endY: y,
        textOffsetY: -25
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
      emit('select-element', selectedElement.value)
    }
    
    const handleRelationshipDoubleClick = (relationship) => {
      event.stopPropagation()
      selectedElement.value = { type: 'relationship', data: relationship }
      emit('open-properties', selectedElement.value)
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
      behaviorNameInput,
      behaviorPropertiesInput,
      entityColors,
      relationshipColors,
      relationshipLabels,
      handleEntityMouseDown,
      handleEntityDoubleClick,
      editBehaviorField,
      getChildElements,
      startResize,
      editEntityName,
      onDrop,
      selectRelationship,
      handleRelationshipDoubleClick,
      getTextAngle,
      getDashArray,
      getMarkerEnd,
      handleCanvasClick,
      deselectAll,
      saveDiagram,
      clearCanvas,
      deleteSelected,
      selectedElement,
      selectedEntityId,
      selectedRelationshipId,
      startDragRelationship,
      startDragText,
      startRotateRelationship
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
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 10px;
  transition: all 0.2s;
  z-index: 10;
  box-sizing: border-box;
}

/* Human - 人型图符 */
.entity-human {
  background-color: #e74c3c;
  width: 100px;
  height: 100px;
}

.human-icon {
  width: 50px;
  height: 60px;
  margin-bottom: 2px;
}

/* Cyber - 粉色圆角矩形 */
.entity-cyber {
  background-color: #ffb6c1;
  color: #333;
  border-radius: 16px;
}

/* Physical - 绿色圆角矩形 */
.entity-physical {
  background-color: #90ee90;
  color: #333;
  border-radius: 16px;
}

/* Physical System - 物理系统容器 */
.entity-physical-system {
  background-color: transparent;
  border: 3px solid #2c3e50;
  border-radius: 4px;
  padding: 0;
  position: relative;
}

.physical-system-content {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  background-color: #f8f9fa;
  border-bottom: 2px solid #2c3e50;
  padding: 8px 12px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.physical-system-header {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  color: #2c3e50;
}

.physical-system-container {
  position: absolute;
  top: 40px;
  left: 0;
  right: 0;
  bottom: 0;
  overflow: hidden;
}

.system-name-input {
  position: absolute;
  top: 8px;
  left: 40px;
  border: 1px dashed #3498db;
  background: transparent;
  padding: 4px 8px;
  font-size: 14px;
  font-weight: 600;
  outline: none;
}

/* Physical Component - 物理组件 */
.entity-physical-component {
  background-color: #90ee90;
  color: #333;
  border-radius: 4px;
  border: 1px solid #2c3e50;
}

.entity-physical-component .entity-content {
  display: flex;
  align-items: center;
  gap: 6px;
}

.entity-physical-component .diamond-symbol {
  font-size: 14px;
  color: #2c3e50;
}

/* Info Service - 信息服务（三角形） */
.entity-info-service {
  background-color: transparent;
  color: #333;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.triangle-icon {
  width: 50px;
  height: 50px;
  margin-bottom: 4px;
}

.triangle-name {
  font-size: 12px;
  font-weight: 600;
  text-align: center;
  color: #2c3e50;
}

.triangle-input {
  width: 80%;
  border: 1px dashed #3498db;
  background: transparent;
  text-align: center;
  font-size: 12px;
  outline: none;
}

/* Process Entity - 过程实体 */
.entity-process-entity {
  background-color: #d3d3d3;
  color: #333;
  border-radius: 4px;
  padding: 0;
  display: flex;
  flex-direction: column;
}

.process-entity-content {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.process-entity-name {
  font-size: 14px;
  font-weight: 600;
  padding: 8px 10px;
  text-align: center;
  color: #2c3e50;
  border-bottom: 1px solid #2c3e50;
}

.process-entity-separator {
  height: 1px;
  background-color: #2c3e50;
  margin: 4px 0;
}

.process-entity-properties {
  flex: 1;
  padding: 8px 10px;
  overflow-y: auto;
}

.property-item {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 6px;
  font-size: 12px;
}

.property-diamond {
  font-size: 12px;
  flex-shrink: 0;
}

.property-diamond.static {
  color: #0066cc;
}

.property-diamond.dynamic {
  color: #800080;
}

.property-text {
  color: #333;
}

/* Behavior - 行为属性层，矩形框 */
.entity-behavior {
  background-color: #f39c12;
  color: #333;
  border-radius: 4px;
  padding: 0;
  display: flex;
  flex-direction: column;
}

.behavior-content {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  position: relative;
}

.behavior-name {
  font-size: 14px;
  font-weight: 600;
  padding: 8px 10px 4px 10px;
  text-align: center;
  color: #2c3e50;
}

.behavior-properties {
  font-size: 12px;
  padding: 4px 10px 8px 10px;
  text-align: center;
  color: #555;
  flex: 1;
}

.behavior-separator {
  position: absolute;
  top: 35%;
  left: 0;
  right: 0;
  height: 1px;
  background-color: #2c3e50;
}

.behavior-name:hover,
.behavior-properties:hover {
  background-color: rgba(0, 0, 0, 0.1);
  cursor: pointer;
}

.behavior-input {
  width: 100%;
  border: none;
  background: transparent;
  text-align: center;
  font-size: 13px;
  outline: none;
  padding: 4px;
  box-sizing: border-box;
  border: 1px dashed #3498db;
  margin: 2px 0;
}

.entity-content {
  display: flex;
  align-items: center;
  gap: 6px;
}

.diamond-symbol {
  font-size: 18px;
  line-height: 1;
}

.entity-name {
  font-size: 13px;
  font-weight: 600;
  line-height: 1.2;
}

.entity-input {
  width: 100%;
  border: none;
  background: transparent;
  text-align: center;
  font-size: 13px;
  font-weight: 600;
  outline: none;
  padding: 0 5px;
  box-sizing: border-box;
}

.entity-cyber .entity-input,
.entity-physical .entity-input {
  color: #333;
}

.entity-human .entity-input {
  color: white;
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

.relationship-text-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 20px;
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