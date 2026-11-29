<template>
  <div class="container">
   
    <form @submit.prevent="salvarProfessor">
      <div class="mb-3">
        <label for="nome" class="form-label">Nome</label>
        <input v-model="teacher.nome" type="text" class="form-control" id="nome" required />
      </div>
      <div class="mb-3">
        <label for="email" class="form-label">Email</label>
        <input v-model="teacher.email" type="email" class="form-control" id="email" required />
      </div>
      <div class="mb-3">
        <label for="cpf" class="form-label">CPF</label>
        <input v-model="teacher.cpf" type="number" class="form-control" id="cpf" required />
      </div>
      <div class="mb-3">
        <label for="telefone" class="form-label">Endereço</label>
        <input v-model="teacher.telefone" type="number" class="form-control" id="telefone" />
      </div>
    
      <button type="submit" class="btn btn-primary">Salvar</button>
    </form>
  </div>
</template>
<script>
import api from "../../services/api";

export default {
  name: "NovoProfessorForm",
  data() {
    return {
      teacher: {
        id: null,
        nome: "",
        email: "",
        cpf: null,
        telefone: null,
       
      },
     
    };
  },
  
  methods: {

    async salvarProfessor() {
      try {
        await api.post("/teachers", this.teacher);
        alert("Professor cadastrado com sucesso!");
        this.voltar();
      } catch (error) {
        console.error("Erro ao salvar professor:", error.response || error);
        if (error.response) {
          alert(`Erro: ${error.response.data.message || "Falha no cadastro"}`);
        } else {
          alert("Erro desconhecido ao salvar professor.");
        }
      }
    },

    voltar() {
      this.$router.push("/professores");
    },
  },


};
</script>

<style scoped>
.container {
  max-width: 600px;
}
</style>