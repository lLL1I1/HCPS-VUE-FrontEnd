<template>
  <div class="properties-panel">
    <div class="panel-header">
      <h4>Properties</h4>
      <button class="close-btn" @click="$emit('close')">×</button>
    </div>
    <div class="panel-content">
      <div class="property-group">
        <label>Name</label>
        <input
          type="text"
          :value="elementName"
          @input="updateName"
          placeholder="Enter name..."
        />
      </div>
      <div class="property-group">
        <label>Description</label>
        <textarea
          :value="elementDescription"
          @input="updateDescription"
          placeholder="Enter description..."
          rows="3"
        ></textarea>
      </div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'PropertiesPanel',
  props: {
    element: {
      type: Object,
      required: true
    }
  },
  emits: ['update-element', 'close'],
  setup(props, { emit }) {
    const elementName = computed(() => {
      if (!props.element) return ''
      if (props.element.type === 'entity') {
        return props.element.data.name || ''
      } else if (props.element.type === 'relationship') {
        return props.element.data.label || ''
      }
      return ''
    })

    const elementDescription = computed(() => {
      if (!props.element) return ''
      if (props.element.type === 'entity') {
        return props.element.data.description || ''
      } else if (props.element.type === 'relationship') {
        return props.element.data.description || ''
      }
      return ''
    })

    const updateName = (event) => {
      const newName = event.target.value
      const updatedElement = { ...props.element }
      if (updatedElement.type === 'entity') {
        updatedElement.data = { ...updatedElement.data, name: newName }
      } else if (updatedElement.type === 'relationship') {
        updatedElement.data = { ...updatedElement.data, label: newName }
      }
      emit('update-element', updatedElement)
    }

    const updateDescription = (event) => {
      const newDescription = event.target.value
      const updatedElement = { ...props.element }
      updatedElement.data = { ...updatedElement.data, description: newDescription }
      emit('update-element', updatedElement)
    }

    return {
      elementName,
      elementDescription,
      updateName,
      updateDescription
    }
  }
}
</script>

<style scoped>
.properties-panel {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 250px;
  background: white;
  border-top: 1px solid #bdc3c7;
  box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.1);
  z-index: 100;
}

.panel-header {
  background: #34495e;
  color: white;
  padding: 10px 20px;
  margin: 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.panel-header h4 {
  margin: 0;
  font-size: 14px;
}

.close-btn {
  background: none;
  border: none;
  color: white;
  font-size: 20px;
  cursor: pointer;
  padding: 0 5px;
  line-height: 1;
}

.close-btn:hover {
  color: #e74c3c;
}

.panel-content {
  padding: 15px 20px;
  display: flex;
  gap: 30px;
}

.property-group {
  flex: 1;
  max-width: 400px;
}

.property-group label {
  display: block;
  font-size: 12px;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 5px;
}

.property-group input,
.property-group textarea {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #bdc3c7;
  border-radius: 4px;
  font-size: 13px;
  box-sizing: border-box;
}

.property-group input:focus,
.property-group textarea:focus {
  outline: none;
  border-color: #3498db;
  box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
}

.property-group textarea {
  resize: vertical;
  min-height: 60px;
}
</style>
