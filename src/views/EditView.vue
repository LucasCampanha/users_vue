<template>
  <div>
    <h2>Editar usuário</h2>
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
            <hr>
            <button class="button is-success" @click="update">Editar</button>
        </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'
export default {
    created() {
        axios.get("http://localhost:8000/user/" + this.$route.params.id, {
            headers: {
                Authorization: "Bearer " + localStorage.getItem('token')
            },
        })
        .then(response => {
            console.log(response);

            this.name = response.data.user.name;
            this.email = response.data.user.email;
            this.id = response.data.user.id;
        })
        .catch(err => {
            console.log(err);
            this.$router.push({name: "home"});
        });
    },
    data() {
        return {
            id: '',
            name: '',
            email: '',
            error: undefined,
        }
    },
    methods: {
        update() {
            axios.put("http://localhost:8000/user", {
                id: this.id,
                name: this.name,
                email: this.email
            }, {
                headers: {
                    Authorization: "Bearer " + localStorage.getItem('token')
                },
            }).then((res) => {
                console.log(res);
                this.error = undefined;
                this.$router.push({name: 'users'});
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