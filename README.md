import React, { useState, useContext, useEffect } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import { TaskContext } from '../context/TaskContext';

const EditTask = () => {
  const { id } = useParams();
  const { tasks, editTask } = useContext(TaskContext);
  const [title, setTitle] = useState('');
  const [description, setDescription] = useState('');
  const navigate = useNavigate();

  useEffect(() => {
    const task = tasks.find(t => t.id === parseInt(id));
    if (task) {
      setTitle(task.title);
      setDescription(task.description);
    }
  }, [id, tasks]);

  const handleSubmit = (e) => {
    e.preventDefault();
    if (title && description) {
      editTask({ id: parseInt(id), title, description });
      navigate('/'); 
    }
  };

  return (
    <div>
      <h1>Editar Tarefa</h1>
      <form onSubmit={handleSubmit}>
        <input
          type="text"
          placeholder="Título"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          required
        />
        <textarea
          placeholder="Descrição"
          value={description}
          onChange={(e) => setDescription(e.target.value)}
          required
        />
        <button type="submit">Salvar</button>
      </form>
      <button onClick={() => navigate('/')}>Voltar</button>
    </div>
  );
};

export default EditTask;
