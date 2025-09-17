<template>
  <div class="container">
    <h2>All Users</h2>

    <ul v-if="users.length">
      <li v-for="(u, index) in users" :key="index">
        {{ u.name }} - {{ u.email }} -{{ u.role }}
      </li>
    </ul>

    <p v-else>No users found.</p>
  </div>
</template>

<script>
export default {
  name: "UserList",
  data() {
    return {
      users: JSON.parse(localStorage.getItem("users")) || []
    };
  }
};
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  padding: 8px;
  border-bottom: 1px solid #ccc;
}
</style>
