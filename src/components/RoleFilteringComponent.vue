<template>
    <div>
        <h2>BasicFilteringComponent</h2>
        <h3>Admins</h3>
        <ul>
            <li v-for="user in adminAsRole" :key="user.id">{{ user.id}} {{ user.name }} {{ user.role }}</li>
        </ul>
       <h3>Finance Managers</h3>
        <ul>
            <li v-for="user in financeManagerAsRole" :key="user.id">{{ user.id}} {{ user.name }} {{ user.role }}</li>
        </ul>
        <h3>Viewers</h3>
        <ul>
            <li v-for="user in viewerAsRole" :key="user.id">{{ user.id}} {{ user.name }} {{ user.role }}</li>
        </ul>
    </div>
</template>

<script>
export default{
    name:'BasicFilteringComponent',
    data(){
        return{
            users:[
                { id: 1, name: 'Mrudula', role: 'Admin'},
                { id: 2, name: 'Dolly', role: 'Finance Manager' },
                { id: 3, name: 'Bhavishya', role: 'Viewer' }
            ]
        }
    },
    computed:{
        adminAsRole(){
            return this.users.filter(user=>(user.role=='Admin'));
        },
        financeManagerAsRole(){
            return this.users.filter(user=>(user.role=='Finance Manager'));
        },
        viewerAsRole(){
            return this.users.filter(user=>(user.role=='Viewer'));
        }
    }
}
</script>