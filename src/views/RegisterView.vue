<template>
  <div>
    <h2>Registro de usuário</h2>
    <hr>

    <div class="columns is-centered">
        <div class="column is-half">
            <div v-if="error != undefined">
                <div class="notification is-danger">
                    <p>{{ error }}</p>
                </div>
                <br>
            </div>
            <p>Nome</p>
            <input type="text" placeholder="Nome do usuário" class="input" v-model="name"/>
            <p>E-mail</p>
            <input type="email" placeholder="Digite o seu e-mail" class="input" v-model="email"/>
            <p>Senha</p>
            <input type="text" placeholder="********" class="input " v-model="password"/>
            <hr>
            <button class="button is-success" @click="register">Cadastrar</button>
        </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'
export default {
    data() {
        return {
            name: '',
            password: '',
            email: '',
            error: undefined,
        }
    },
    methods: {
        register() {
            axios.post("http://localhost:8000/user", {
                name: this.name,
                password: this.password,
                email: this.email
            }).then((res) => {
                console.log(res);
                this.error = undefined;
                this.$router.push({name: 'home'});
            }).catch(err => {
                console.log(err.response);
                this.error = err.response.data.error;
            });
        }
    }
}
</script>

<style>

</style>