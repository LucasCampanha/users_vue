<template>
  <div>
    <h1>Painel Adm!</h1>
    
    <table class="table">
      <thead>
        <tr>
          <th>Nome</th>
          <th>E-mail</th>
          <th>Cargo</th>
          <th>Ações</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="user in users" :key="user.id">
          <td>{{user.name}}</td>
          <td>{{ user.email }}</td>
          <td>{{ processRole(user.role)}}</td>
          <td>
            <router-link :to="{name: 'UsersEdit', params: {id: user.id}}"><button class="button is-success" >Editar</button> |</router-link>
            <button class="button is-danger" @click="activeModal(user.id)">Deletar</button>
          </td>
        </tr>
      </tbody>
    </table>

    <div :class="{modal: true, 'is-active': showModal}">
      <div class="modal-background"></div>
      <div class="modal-content">
        <div class="card">
          <header class="card-header">
            <p class="card-header-title">Você quer realmente deletar esse usuário?</p>
            <button class="card-header-icon" aria-label="more options">
              <span class="icon">
                <i class="fas fa-angle-down" aria-hidden="true"></i>
              </span>
            </button>
          </header>
          <div class="card-content">
            <div class="content">
              A ação de deletar é irreversível. Deseja prosseguir?
            </div>
          </div>
          <footer class="card-footer">
            <a href="#" class="card-footer-item" @click="hideModal()">Cancelar</a>
            <a href="#" class="card-footer-item" @click="deleteUser()">Sim, quero deletar</a>
          </footer>
        </div>
      </div>
      <button class="modal-close is-large" aria-label="close" @click="hideModal()"></button>
    </div>



  </div>
</template>

<script>
import axios from 'axios';
export default {
  created() {
    var req = {
      headers: {
        Authorization: "Bearer " + localStorage.getItem('token')
      }
    }
    axios.get("http://localhost:8000/user", req).then(response => {
      console.log(response);
      this.users = response.data;
    }).catch(err => {
      console.log(err);
    });
  },
  data() {
    return {
      users: [],
      showModal: false,
      deleteUserId: -1,
    }
  },
  methods: {
    updateList() {
      var req = {
        headers: {
          Authorization: "Bearer " + localStorage.getItem('token')
        }
      }
      axios.get("http://localhost:8000/user", req).then(response => {
        console.log(response);
        this.users = response.data;
      }).catch(err => {
        console.log(err);
      });
    },
    hideModal() {
      this.showModal = false;
    },
    activeModal(id) {
      console.log("Id do user " + id);
      this.deleteUserId = id;
      this.showModal = true;
    },
    deleteUser() {
      console.log(this.deleteUserId);
      axios.delete("http://localhost:8000/user", {
        headers: {
          Authorization: "Bearer " + localStorage.getItem('token')
        },
        data: {
          id: this.deleteUserId
        }
      })
      .then(response => {
        console.log(response);
        this.updateList();
        this.showModal = false;
      })
      .catch(err => {
        console.log(err);
        this.showModal = false;
      });
    },
    processRole(value) {
      if (value == 0) {
        return "Usuário";
      } else if (value == 1) {
        return "Admin";
      } else {
        return "Desconhecido";
      }
    }
  }
}
</script>

<style>

</style>