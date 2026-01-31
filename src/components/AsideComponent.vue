<script setup>
const emit = defineEmits(['send-menu'])
const props= defineProps({
    active: {
        type: String,
        required : true
    }
})

const menus =[
    {
        title: 'Home', valeur:'home'
    },
     {
        title: 'Book manager', valeur:'books'
    }, 
    {
        title: 'Users', valeur:'users'
    }, 
    {
        title: 'Reports', valeur:'reports'
    }, 
    {
        title: 'Settings', valeur:'settings'
    }
]
const sendMenuName = (menuName) =>{
    emit('send-menu',menuName)
}
</script>


<template>

<aside class="sidebar">
  <h2>Dashboard</h2>
  <ul>
    <li 
    
    v-for="(menu,index) in menus" 
    :key="index"
    @click="sendMenuName(menu)" 
    :class="menu.valeur===active ? 'active' : ''"
    >
    {{menu.title}}
</li>
    
  </ul>
</aside>

</template>


<style scoped>
.sidebar {
  width: 220px;
  background: #1e293b;
  color: white;
  padding: 20px;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  padding: 10px;
  cursor: pointer;
}
li.active {
  background: #334155;
  border-radius: 6px;
}
</style>