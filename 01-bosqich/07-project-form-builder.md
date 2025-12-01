# 📘 7-Kun: Loyiha - Dynamic Form Builder

> **Maqsad:** Dinamik forma yaratuvchi ilova - turli input turlarini qo'shish va boshqarish
> **Vaqt:** 3-4 soat
> **Darajasi:** O'rta

---

## 📋 Loyiha Haqida

Bu loyihada **Dynamic Form Builder** yaratamiz - foydalanuvchi o'zi forma yaratishi mumkin:

### Xususiyatlar:
- ✅ Turli input turlari (text, email, number, textarea, select, checkbox, radio)
- ✅ Maydonlarni qo'shish, o'chirish, tartibini o'zgartirish
- ✅ Validation qoidalari (required, min, max, pattern)
- ✅ Real-time preview
- ✅ JSON export/import
- ✅ Form submission

---

## 🚀 To'liq Kod

```vue
<script setup>
import { ref, computed, watch } from 'vue'

// ==================== STATE ====================
const formFields = ref([])
const formData = ref({})
const showPreview = ref(true)
const exportedJson = ref('')

// Field turlari
const fieldTypes = [
  { value: 'text', label: 'Matn', icon: '📝' },
  { value: 'email', label: 'Email', icon: '📧' },
  { value: 'number', label: 'Raqam', icon: '🔢' },
  { value: 'textarea', label: 'Textarea', icon: '📄' },
  { value: 'select', label: 'Select', icon: '📋' },
  { value: 'checkbox', label: 'Checkbox', icon: '☑️' },
  { value: 'radio', label: 'Radio', icon: '🔘' },
  { value: 'date', label: 'Sana', icon: '📅' }
]

// ==================== COMPUTED ====================
const isFormValid = computed(() => {
  return formFields.value.every(field => {
    if (!field.required) return true
    const value = formData.value[field.name]
    return value !== undefined && value !== '' && value !== null
  })
})

// ==================== METHODS ====================
// Yangi maydon qo'shish
function addField(type) {
  const id = Date.now()
  const field = {
    id,
    type,
    name: `field_${id}`,
    label: `Yangi ${type} maydon`,
    placeholder: '',
    required: false,
    options: type === 'select' || type === 'radio' ? ['Option 1', 'Option 2'] : [],
    validation: {
      min: null,
      max: null,
      pattern: ''
    }
  }
  
  formFields.value.push(field)
  formData.value[field.name] = type === 'checkbox' ? false : ''
}

// Maydonni o'chirish
function removeField(id) {
  const index = formFields.value.findIndex(f => f.id === id)
  if (index !== -1) {
    const field = formFields.value[index]
    delete formData.value[field.name]
    formFields.value.splice(index, 1)
  }
}

// Maydonni yuqoriga ko'tarish
function moveUp(index) {
  if (index > 0) {
    const temp = formFields.value[index]
    formFields.value[index] = formFields.value[index - 1]
    formFields.value[index - 1] = temp
  }
}

// Maydonni pastga tushirish
function moveDown(index) {
  if (index < formFields.value.length - 1) {
    const temp = formFields.value[index]
    formFields.value[index] = formFields.value[index + 1]
    formFields.value[index + 1] = temp
  }
}

// Option qo'shish
function addOption(field) {
  field.options.push(`Option ${field.options.length + 1}`)
}

// Option o'chirish
function removeOption(field, index) {
  field.options.splice(index, 1)
}

// JSON export
function exportForm() {
  exportedJson.value = JSON.stringify({
    fields: formFields.value,
    data: formData.value
  }, null, 2)
}

// JSON import
function importForm() {
  try {
    const data = JSON.parse(exportedJson.value)
    formFields.value = data.fields || []
    formData.value = data.data || {}
    alert('Import muvaffaqiyatli!')
  } catch (e) {
    alert('JSON formati noto\'g\'ri!')
  }
}

// Form submit
function submitForm() {
  if (!isFormValid.value) {
    alert('Iltimos, barcha majburiy maydonlarni to\'ldiring!')
    return
  }
  
  console.log('Form data:', formData.value)
  alert('Forma yuborildi! Console ni tekshiring.')
}

// Formani tozalash
function clearForm() {
  formFields.value = []
  formData.value = {}
}
</script>

<template>
  <div class="form-builder">
    <header>
      <h1>🏗️ Dynamic Form Builder</h1>
    </header>
    
    <div class="main-content">
      <!-- Builder Panel -->
      <div class="builder-panel">
        <h2>Maydon qo'shish</h2>
        
        <div class="field-types">
          <button 
            v-for="type in fieldTypes" 
            :key="type.value"
            @click="addField(type.value)"
            class="type-btn"
          >
            {{ type.icon }} {{ type.label }}
          </button>
        </div>
        
        <!-- Fields List -->
        <div class="fields-list">
          <h3>Maydonlar ({{ formFields.length }})</h3>
          
          <div 
            v-for="(field, index) in formFields" 
            :key="field.id"
            class="field-config"
          >
            <div class="field-header">
              <span>{{ fieldTypes.find(t => t.value === field.type)?.icon }} {{ field.type }}</span>
              <div class="field-actions">
                <button @click="moveUp(index)" :disabled="index === 0">↑</button>
                <button @click="moveDown(index)" :disabled="index === formFields.length - 1">↓</button>
                <button @click="removeField(field.id)" class="delete">✕</button>
              </div>
            </div>
            
            <div class="field-settings">
              <label>
                Label:
                <input v-model="field.label" type="text">
              </label>
              
              <label>
                Name:
                <input v-model="field.name" type="text">
              </label>
              
              <label>
                Placeholder:
                <input v-model="field.placeholder" type="text">
              </label>
              
              <label class="checkbox-label">
                <input type="checkbox" v-model="field.required">
                Majburiy
              </label>
              
              <!-- Options for select/radio -->
              <div v-if="field.type === 'select' || field.type === 'radio'" class="options-config">
                <p>Options:</p>
                <div v-for="(opt, i) in field.options" :key="i" class="option-item">
                  <input v-model="field.options[i]" type="text">
                  <button @click="removeOption(field, i)">✕</button>
                </div>
                <button @click="addOption(field)" class="add-option">+ Option</button>
              </div>
            </div>
          </div>
          
          <p v-if="formFields.length === 0" class="empty">
            Maydon qo'shish uchun yuqoridagi tugmalarni bosing
          </p>
        </div>
        
        <!-- Export/Import -->
        <div class="export-section">
          <h3>Export / Import</h3>
          <textarea v-model="exportedJson" placeholder="JSON..."></textarea>
          <div class="export-actions">
            <button @click="exportForm">📤 Export</button>
            <button @click="importForm">📥 Import</button>
            <button @click="clearForm" class="clear">🗑️ Tozalash</button>
          </div>
        </div>
      </div>
      
      <!-- Preview Panel -->
      <div class="preview-panel">
        <h2>
          Preview
          <button @click="showPreview = !showPreview" class="toggle-btn">
            {{ showPreview ? '👁️' : '👁️‍🗨️' }}
          </button>
        </h2>
        
        <form v-if="showPreview" @submit.prevent="submitForm" class="preview-form">
          <div 
            v-for="field in formFields" 
            :key="field.id"
            class="form-field"
          >
            <label :for="field.name">
              {{ field.label }}
              <span v-if="field.required" class="required">*</span>
            </label>
            
            <!-- Text, Email, Number, Date -->
            <input
              v-if="['text', 'email', 'number', 'date'].includes(field.type)"
              v-model="formData[field.name]"
              :type="field.type"
              :id="field.name"
              :placeholder="field.placeholder"
              :required="field.required"
            >
            
            <!-- Textarea -->
            <textarea
              v-else-if="field.type === 'textarea'"
              v-model="formData[field.name]"
              :id="field.name"
              :placeholder="field.placeholder"
              :required="field.required"
              rows="4"
            ></textarea>
            
            <!-- Select -->
            <select
              v-else-if="field.type === 'select'"
              v-model="formData[field.name]"
              :id="field.name"
              :required="field.required"
            >
              <option value="">Tanlang...</option>
              <option v-for="opt in field.options" :key="opt" :value="opt">
                {{ opt }}
              </option>
            </select>
            
            <!-- Checkbox -->
            <div v-else-if="field.type === 'checkbox'" class="checkbox-field">
              <input
                type="checkbox"
                v-model="formData[field.name]"
                :id="field.name"
              >
            </div>
            
            <!-- Radio -->
            <div v-else-if="field.type === 'radio'" class="radio-group">
              <label v-for="opt in field.options" :key="opt" class="radio-label">
                <input
                  type="radio"
                  v-model="formData[field.name]"
                  :name="field.name"
                  :value="opt"
                >
                {{ opt }}
              </label>
            </div>
          </div>
          
          <button 
            v-if="formFields.length > 0" 
            type="submit"
            :disabled="!isFormValid"
            class="submit-btn"
          >
            Yuborish
          </button>
          
          <p v-if="formFields.length === 0" class="empty">
            Forma bo'sh. Chap paneldan maydon qo'shing.
          </p>
        </form>
        
        <!-- Form Data Preview -->
        <div v-if="formFields.length > 0" class="data-preview">
          <h3>Form Data:</h3>
          <pre>{{ JSON.stringify(formData, null, 2) }}</pre>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
/* Stillar */
.form-builder {
  min-height: 100vh;
  background: #f5f5f5;
}

header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px;
  text-align: center;
}

.main-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  padding: 20px;
  max-width: 1400px;
  margin: 0 auto;
}

.builder-panel, .preview-panel {
  background: white;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.field-types {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.type-btn {
  padding: 10px 15px;
  border: 2px solid #667eea;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

.type-btn:hover {
  background: #667eea;
  color: white;
}

.field-config {
  border: 1px solid #ddd;
  border-radius: 8px;
  margin-bottom: 15px;
  overflow: hidden;
}

.field-header {
  display: flex;
  justify-content: space-between;
  padding: 10px;
  background: #f9f9f9;
}

.field-settings {
  padding: 15px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.field-settings label {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.field-settings input[type="text"] {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.preview-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-field label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
}

.form-field input,
.form-field textarea,
.form-field select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.required {
  color: red;
}

.submit-btn {
  padding: 15px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

.submit-btn:disabled {
  background: #ccc;
}

.data-preview {
  margin-top: 20px;
  padding: 15px;
  background: #f9f9f9;
  border-radius: 8px;
}

.data-preview pre {
  font-size: 12px;
  overflow-x: auto;
}

@media (max-width: 900px) {
  .main-content {
    grid-template-columns: 1fr;
  }
}
</style>
```

---

## 📝 O'rganilgan Tushunchalar

1. **Dynamic component rendering** - turli input turlari
2. **Array manipulation** - maydonlarni qo'shish, o'chirish, tartibini o'zgartirish
3. **Nested v-model** - formData[field.name]
4. **JSON export/import** - ma'lumotlarni saqlash
5. **Form validation** - computed bilan

---

## 🔗 Keyingi Loyiha

[08-Kun: Loyiha - Product Filter →](./08-project-product-filter.md)
