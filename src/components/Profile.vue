<template>
  <div class="profile-container">
    <h2>Personal Profile</h2>
    <div v-if="user" class="profile-content">
      <div class="profile-info">
        <h3>User Information</h3>
        <div class="info-item">
          <label>Username:</label>
          <span>{{ user.username }}</span>
        </div>
        <div class="info-item">
          <label>Email:</label>
          <span>{{ user.email }}</span>
        </div>
        <div class="info-item">
          <label>User ID:</label>
          <span>{{ user.id }}</span>
        </div>
        <div class="info-item">
          <label>Created At:</label>
          <span>{{ formatDate(user.createdAt) }}</span>
        </div>
      </div>
      <div class="profile-actions">
        <button class="btn btn-primary" @click="toggleEditMode">Edit Profile</button>
        <button class="btn btn-danger" @click="logout">Logout</button>
      </div>
      <div v-if="editMode" class="edit-form">
        <h3>Edit Profile</h3>
        <form @submit.prevent="updateProfile">
          <div class="form-group">
            <label for="edit-username">Username</label>
            <input type="text" id="edit-username" v-model="editForm.username" required>
          </div>
          <div class="form-group">
            <label for="edit-email">Email</label>
            <input type="email" id="edit-email" v-model="editForm.email" required>
          </div>
          <div class="form-actions">
            <button type="submit" class="btn btn-primary">Save Changes</button>
            <button type="button" class="btn btn-secondary" @click="toggleEditMode">Cancel</button>
          </div>
        </form>
      </div>
    </div>
    <div v-else-if="loading" class="loading">Loading...</div>
    <div v-else class="error">Failed to load user information</div>
  </div>
</template>

<script>
export default {
  name: 'Profile',
  data() {
    return {
      user: null,
      loading: true,
      editMode: false,
      editForm: {
        username: '',
        email: ''
      }
    }
  },
  mounted() {
    this.getUserProfile();
  },
  methods: {
    getUserProfile() {
      const token = localStorage.getItem('token');
      if (!token) {
        this.$router.push('/login');
        return;
      }
      
      this.loading = true;
      fetch('http://localhost:8080/api/users/me', {
        method: 'GET',
        headers: {
          'Authorization': 'Bearer ' + token,
          'Content-Type': 'application/json'
        }
      })
      .then(response => {
        if (response.status === 401) {
          localStorage.removeItem('token');
          localStorage.removeItem('user');
          this.$router.push('/login');
          return;
        }
        return response.json();
      })
      .then(data => {
        this.user = data;
        this.editForm = { ...data };
        this.loading = false;
      })
      .catch(error => {
        console.error('Error:', error);
        this.loading = false;
      });
    },
    toggleEditMode() {
      this.editMode = !this.editMode;
      if (this.editMode) {
        this.editForm = { ...this.user };
      }
    },
    updateProfile() {
      const token = localStorage.getItem('token');
      fetch('http://localhost:8080/api/users/me', {
        method: 'PUT',
        headers: {
          'Authorization': 'Bearer ' + token,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(this.editForm)
      })
      .then(response => response.json())
      .then(data => {
        this.user = data;
        this.editMode = false;
        alert('Profile updated successfully!');
      })
      .catch(error => {
        console.error('Error:', error);
        alert('Failed to update profile');
      });
    },
    logout() {
      localStorage.removeItem('token');
      localStorage.removeItem('user');
      this.$router.push('/');
    },
    formatDate(dateString) {
      if (!dateString) return '';
      const date = new Date(dateString);
      return date.toLocaleString();
    }
  }
}
</script>

<style scoped>
.profile-container {
  max-width: 800px;
  margin: 50px auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #fff;
}

h2 {
  text-align: center;
  margin-bottom: 20px;
  color: #333;
}

.profile-content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.profile-info {
  background-color: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
}

.profile-info h3 {
  margin-bottom: 15px;
  color: #555;
}

.info-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  padding: 5px 0;
  border-bottom: 1px solid #eee;
}

.info-item:last-child {
  border-bottom: none;
}

.info-item label {
  font-weight: bold;
  color: #666;
}

.profile-actions {
  display: flex;
  gap: 10px;
  justify-content: center;
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

.btn-primary {
  background-color: #4CAF50;
  color: white;
}

.btn-primary:hover {
  background-color: #45a049;
}

.btn-danger {
  background-color: #f44336;
  color: white;
}

.btn-danger:hover {
  background-color: #da190b;
}

.btn-secondary {
  background-color: #e0e0e0;
  color: #333;
}

.btn-secondary:hover {
  background-color: #bdbdbd;
}

.edit-form {
  margin-top: 20px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #fafafa;
}

.edit-form h3 {
  margin-bottom: 15px;
  color: #555;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #555;
}

input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
}

.loading, .error {
  text-align: center;
  padding: 20px;
  font-size: 18px;
}

.error {
  color: #f44336;
}
</style>
