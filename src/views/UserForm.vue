<template>
    <div id="form-container">
        <h2>Create User</h2>
        <form @submit.prevent="handleSubmit">
            <div class="form-group">
                <label>Name</label>
                <input v-model="user.name" type="text" placeholder="Enter your Name " required/>
                <p v-if="errors.name" class="error">{{ errors.name }}</p>
            </div>

             <div class="form-group">
                <label>Email</label>
                <input v-model="user.email" type="text"/>
                <p v-if="errors.email" class="error">{{ errors.email }}</p>
            </div>

             <div class="form-group">
                <label>Role</label>
                <select v-model="user.role">
                    <option disabled value="">Select Role</option>
                    <option>Admin</option>
                    <option>Finance Manager</option>
                    <option> Viewer</option>
                </select>
                <p v-if="errors.role" class="error">{{ errors.role}}</p>
            </div>

            <button type="submit" class="submit-btn">Save Details</button>
        </form>
    </div>
</template>

<script>
export default{
    name:'UserForm',
    data(){
        return{
            user:{
                name:"",
                email:"",
                role:""
            },
            errors:{

            }
        }
    },
    methods:{
        validateForm(){
            this.errors={};
            if(!this.user.name) this.errors.name="Name is required";
            if(!this.user.email.match(/[a-z]/)) this.errors.email='Valid email is required';
            if(!this.user.role) this.errors.role='Role is required';
            return Object.keys(this.errors).length==0;
        },
        handleSubmit(){
            if(this.validateForm()){
                alert("User Saved : "+JSON.stringify(this.user));
            }
            localStorage.setItem("users",JSON.stringify(this.user));
            //localStorage.clear();
        }

    }
}

</script>

<style>
.error{
    color:red;
    font-size:12px;
}
.form-container{
    max-width: 400px;
    margin: 50px auto;
    padding: 25px;
    background: black;
    border-radius: 12px;
    border-color: black;
    box-shadow: 0px 4px 12px rgba(0,0,0,0.1);
}
h2{
    text-align: center;
    margin-bottom: 20px;
    color: black;
}
.form-group{
    margin-bottom: 15px;
    display: flex;
    flex-direction: column;
    color: black;
}
label {
  margin-bottom: 6px;
  font-weight: 600;
  color: black;
}

input {
  padding: 10px;
  border: 1px solid black;
  border-radius: 8px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s ease-in-out;
}

input:focus {
  border-color: #4a90e2;
  box-shadow: 0px 0px 4px rgba(74, 144, 226, 0.5);
}

.submit-btn {
  width: 100%;
  padding: 12px;
  background: #4a90e2;
  color: black;
  font-size: 16px;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.3s ease-in-out;
}

.submit-btn:hover {
  background: #357ab8;
}
</style>