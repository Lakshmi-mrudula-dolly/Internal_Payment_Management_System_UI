<script>
import UserForm from './views/UserForm.vue';
import UsersList from './views/UsersList.vue';
export default{
  name:'App',
  components:{
    UserForm,
    UsersList
  }
}
</script>

<template>
  <div>
     <UserForm/>
     <UsersList/>
  </div>
</template>
