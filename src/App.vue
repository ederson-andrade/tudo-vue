<script setup>
import { reactive } from 'vue';

const estado = reactive({
  filtro: "todas",
  TarefaTemporaria: "",
  tarefas: [
    {
      titulo: "Estudar Python",
      finalizada: false
    },
    {
      titulo: "Estudar Java",
      finalizada: false
    },
    {
      titulo: "Estudar Css",
      finalizada: true
    },
  ]
})

const getTarefasPendentes = () => {
  return estado.tarefas.filter(tarefa => !tarefa.finalizada)
}
const getTarefasfinalizadas = () => {
  return estado.tarefas.filter(tarefa => tarefa.finalizada)
}

const getTarefasfiltradas = () => {
  const { filtro } = estado;

  switch (filtro) {
    case 'pendentes':
      return getTarefasPendentes();
    case 'finalizadas':
      return getTarefasfinalizadas();
    default:
      return estado.tarefas
  }
}

const cadastraTarefa = () => {
  const tarefaNova = {
    titulo: estado.TarefaTemporaria,
    Finalizada: false
  }
  estado.tarefas.push(tarefaNova)
  estado.TarefaTemporaria = ""
}
</script>

<template>
<div class="container">
  <header class="p-5 mb-4 mt-4 bg-light rounded-3">
    <h1>Minhas Tarefas</h1>
    <p>Você tem {{ getTarefasPendentes().length }} tarefas pendentes</p>
  </header>
  <form @submit.prevent="cadastraTarefa">
    <div class="row">
      <div class="col">
        <input :value="estado.TarefaTemporaria" @change="evento => estado.TarefaTemporaria = evento.target.value" required type="text" placeholder="Digite aqui a descrição da tarefa" class="form-control">
      </div>
      <div class="col-md-2">
        <button type="submit" class="btn btn-primary">Cadastrar</button>
      </div>
      <div class="col-md-2">
        <select @change="evento => estado.filtro = evento.target.value" class="form-control">
          <option value="todas">Todas Tarefas</option>
          <option value="pendentes">Pendentes</option>
          <option value="finalizadas">Finalizadas</option>
        </select>
      </div>
    </div>
  </form>
  <ul class="list-group mt-4">
    <li class="list-group-item" v-for="tarefa in getTarefasfiltradas()">
      <input @change="evento => tarefa.finalizada = evento.target.checked" type="checkbox" :checked="tarefa.finalizada" :id="tarefa.titulo" >
      <label :class="{done: tarefa.finalizada}" class="ms-3" :for="tarefa.titulo"></label>
      {{ tarefa.titulo }}
    </li>
  </ul>
</div>
</template>

<style scoped>
.done{
  text-decoration: line-through;
}
</style>
