<template>
  <div class="auth-container">
    <h2>Register</h2>
    <form @submit.prevent="register">
      <div class="form-group">
        <label for="username">Username</label>
        <input type="text" id="username" v-model="registerForm.username" required minlength="3" maxlength="20">
      </div>
      <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email" v-model="registerForm.email" required>
      </div>
      <div class="form-group">
        <label for="password">Password</label>
        <input type="password" id="password" v-model="registerForm.password" required minlength="6">
      </div>
      <div class="form-group">
        <label for="confirmPassword">Confirm Password</label>
        <input type="password" id="confirmPassword" v-model="registerForm.confirmPassword" required minlength="6">
        <div v-if="registerForm.password !== registerForm.confirmPassword" class="password-mismatch">
          Passwords do not match
        </div>
      </div>
      <div class="form-actions">
        <button type="submit" class="btn btn-primary" :disabled="registerForm.password !== registerForm.confirmPassword">
          Register
        </button>
      </div>
    </form>
    <div v-if="error" class="error-message">{{ error }}</div>
    <div v-if="success" class="success-message">{{ success }}</div>
  </div>
</template>

<script>
export default {
  name: 'Register',
  data() {
    return {
      registerForm: {
        username: '',
        email: '',
        password: '',
        confirmPassword: ''
      },
      error: '',
      success: ''
    }
  },
  methods: {
    register() {
      this.error = '';
      this.success = '';
      
      // Remove confirmPassword before sending to API
      const { confirmPassword, ...userData } = this.registerForm;
      
      fetch('http://localhost:8080/api/auth/signup', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(userData)
      })
      .then(response => response.json())
      .then(data => {
        if (data === 'User registered successfully!') {
          this.success = 'Registration successful! You can now login.';
          this.registerForm = { username: '', email: '', password: '', confirmPassword: '' };
        } else {
          this.error = data || 'Registration failed';
        }
      })
      .catch(error => {
        this.error = 'An error occurred during registration';
        console.error('Error:', error);
      });
    }
  }
}
</script>

<style scoped>
.auth-container {
  max-width: 400px;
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

.password-mismatch {
  color: #f44336;
  font-size: 12px;
  margin-top: 5px;
}

.form-actions {
  text-align: center;
  margin-top: 20px;
}

.btn-primary {
  padding: 10px 40px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.btn-primary:hover:not(:disabled) {
  background-color: #45a049;
}

.btn-primary:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}

.error-message {
  margin-top: 15px;
  color: #f44336;
  text-align: center;
}

.success-message {
  margin-top: 15px;
  color: #4CAF50;
  text-align: center;
}
</style>
