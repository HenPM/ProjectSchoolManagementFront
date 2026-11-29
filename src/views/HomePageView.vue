<template>
  <div class="home-container">
    <header class="hero">
      <h1>Bem-vindo ao Sistema de Gestão Acadêmica</h1>
      <p>Gerencie facilmente alunos, cursos e professores.</p>
      <button @click="irParaCursos" class="btn btn-primary">Explore os Cursos</button>
    </header>

    <section class="features">
      <div class="feature">
        <h2>Alunos</h2>
        <p>Acompanhe o progresso e informações dos alunos matriculados em diferentes cursos.</p>
        <router-link to="/alunos" class="btn btn-outline-primary">Gerenciar Alunos</router-link>
      </div>
      <div class="feature">
        <h2>Cursos</h2>
        <p>Crie, edite e organize os cursos disponíveis no sistema.</p>
        <router-link to="/cursos" class="btn btn-outline-primary">Gerenciar Cursos</router-link>
      </div>
      <div class="feature">
        <h2>Professores</h2>
        <p>Gerencie o corpo docente e relacione professores aos cursos ofertados.</p>
        <router-link to="/professores" class="btn btn-outline-primary">Gerenciar Professores</router-link>
      </div>
    </section>

    <footer class="footer">
      <p>&copy; 2024 Sistema Acadêmico - Todos os direitos reservados.</p>
    </footer>
  </div>
</template>

<script>
export default {
  name: "HomeView",
  methods: {
    irParaCursos() {
      this.$router.push("/cursos");
    },
  },
};
</script>

<style scoped>
.home-container {
  font-family: 'Arial', sans-serif;
  color: #333;
  margin: 0 auto;
  max-width: 1200px;
  padding: 20px;
  text-align: center;
}

.hero {
  background-color: #007bff;
  color: white;
  padding: 50px 20px;
  border-radius: 10px;
  margin-bottom: 30px;
}

.hero h1 {
  font-size: 2.5rem;
  margin-bottom: 20px;
}

.hero p {
  font-size: 1.2rem;
  margin-bottom: 30px;
}

.hero .btn {
  font-size: 1rem;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.features {
  display: flex;
  justify-content: space-around;
  margin: 30px 0;
}

.feature {
  background-color: #f8f9fa;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 20px;
  width: 30%;
  box-shadow: 0px 4px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s;
}

.feature:hover {
  transform: translateY(-5px);
}

.feature h2 {
  color: #007bff;
  margin-bottom: 15px;
}

.feature p {
  margin-bottom: 20px;
  font-size: 0.9rem;
}

.feature .btn {
  font-size: 0.9rem;
}

.footer {
  margin-top: 30px;
  padding: 20px 0;
  background-color: #f8f9fa;
  border-top: 1px solid #ddd;
}
</style>

