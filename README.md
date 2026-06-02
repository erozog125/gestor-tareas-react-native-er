# 📘 Guía de Aprendizaje: Construcción de un Gestor de Tareas desde Cero

¡Bienvenidos, muchachos! En este laboratorio práctico vamos a construir nuestra primera aplicación del mundo real en React Native: **Task Master**

Este taller está diseñado para entender tres pilares fundamentales del desarrollo móvil moderno:
1. **La importancia de los Componentes:** Cómo dividir una interfaz compleja en piezas de código pequeñas, reutilizables y fáciles de mantener.
2. **El Estado (`useState`):** La memoria de nuestra aplicación (dónde se guardan las tareas y cómo reacciona la pantalla cuando el usuario interactúa).
3. **El Ciclo de Vida (`useEffect`):** Cómo ejecutar código automáticamente apenas se abre la aplicación (para cargar datos iniciales).

---

## 🛠️ Fase 1: Creación del Proyecto e Instalación desde Cero

Antes de tirar la primera línea de código, necesitamos preparar nuestro entorno de desarrollo utilizando **Expo** y **NPM**.

### 1. Inicializar el proyecto con Expo
Abra la terminal de su computadora, ubíquese en su carpeta de proyectos y ejecute el siguiente comando para crear una aplicación React Native limpia con JavaScript puro:

```bash
npx create-expo-app gestor-tareas-react-native-er --template blank
(Esto creará una carpeta llamada gestor-tareas-react-native-er con la estructura base mínima).

2. Acceder a la carpeta del proyecto
Bash
cd gestor-tareas-react-native-er
3. Instalar las dependencias web necesarias
Como en esta sesión probaremos nuestra aplicación directamente en el navegador, debemos instalar el soporte para Web que requiere Expo:

Bash
npx expo install react-dom react-native-web @expo/metro-runtime
4. Levantar el servidor de desarrollo
Para compilar y ver los cambios en tiempo real en el navegador, ejecute:

Bash
npm run web
(Se abrirá automáticamente una pestaña en su navegador, usualmente en http://localhost:8081 o similar).

📁 Fase 2: Comprendiendo los Componentes y la Arquitectura
En React Native, todo es un componente. Si miramos el diseño móvil (MockupGestor.jpg), la pantalla no es un solo bloque sólido; está compuesta por piezas individuales. Vamos a estructurar nuestro proyecto creando una carpeta llamada src y dentro otra llamada components.

Cree la siguiente estructura en la raíz de su proyecto:

Plaintext
├── App.js
└── src/
    └── components/
        ├── Header.js
        ├── TaskInput.js
        └── TaskItem.js
💡 Regla de oro para este laboratorio: No usaremos exportaciones por defecto (export default Component). En su lugar, utilizaremos Funciones de Flecha (Arrow Functions) y Exportaciones Nombradas (export const ...). Esto nos garantiza un autocompletado exacto en el editor y evita errores al nombrar los archivos.

💻 Fase 3: Construcción de los Componentes (Paso a Paso)
Paso 3.1: El Encabezado (src/components/Header.js)
Este componente es puramente visual (estático). Su única función es mostrar el título superior de la aplicación.

Cree el archivo e inserte el siguiente código:

JavaScript
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

// Usamos una función de flecha y exportación nombrada directa
export const Header = () => {
  return (
    <View style="{styles.headerContainer}">
      <Text style="{styles.headerText}">☑ Task Master</Text>
    </View>
  );
};

// Estilos nativos del componente
const styles = StyleSheet.create({
  headerContainer: {
    width: '100%',
    paddingVertical: 16,
    paddingHorizontal: 20,
    borderBottomWidth: 1,
    borderBottomColor: '#E2E8F0',
    backgroundColor: '#FFFFFF',
  },
  headerText: {
    fontSize: 18,
    fontWeight: '700',
    color: '#0F172A',
  },
});
Paso 3.2: El Formulario de Entrada (src/components/TaskInput.js)
Aquí empezamos con la interactividad. Este componente necesita una "memoria interna" temporal para guardar lo que el usuario está escribiendo antes de hundir el botón. Para eso usamos el Hook useState.

text: Almacena el string actual del campo de texto.

setText: Es la única función autorizada para modificar ese texto.

Cree el archivo e inserte el siguiente código:

JavaScript
import React, { useState } from 'react';
import { View, TextInput, TouchableOpacity, Text, StyleSheet } from 'react-native';

export const TaskInput = ({ onAddTask }) => {
  // Inicializamos el estado del texto como un string vacío
  const [text, setText] = useState('');

  const handlePress = () => {
    // Validación básica: .trim() elimina los espacios en blanco al inicio y al final
    if (text.trim().length === 0) {
      alert('Por favor, parce, escriba una descripción válida para la tarea.');
      return;
    }
    
    // Le enviamos el texto al componente padre (App.js)
    onAddTask(text);
    
    // Limpiamos el input para que quede listo para una nueva tarea
    setText('');
  };

  return (
    <View style="{styles.inputCard}">
      <TextInput // Cada actualiza el estado multiline onChangeText="{setText}" placeholder="Enter new task description..." placeholderTextColor="#94A3B8" presione que style="{styles.input}" tecla, una usuario value="{text}"/>
      <TouchableOpacity activeOpacity="{0.8}" onPress="{handlePress}" style="{styles.button}">
        <Text style="{styles.buttonText}">+ Add</Text>
      </TouchableOpacity>
    </View>
  );
};

const styles = StyleSheet.create({
  inputCard: {
    backgroundColor: '#FFFFFF',
    borderRadius: 12,
    padding: 16,
    marginBottom: 24,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.05,
    shadowRadius: 8,
    elevation: 2, // Sombra requerida para visualización en Android
  },
  input: {
    borderWidth: 1,
    borderColor: '#CBD5E1',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
    color: '#334155',
    textAlignVertical: 'top',
    minHeight: 60,
    marginBottom: 12,
  },
  button: {
    backgroundColor: '#1D4ED8', // Azul corporativo del mockup
    borderRadius: 8,
    paddingVertical: 12,
    alignItems: 'center',
    justifyContent: 'center',
  },
  buttonText: {
    color: '#FFFFFF',
    fontSize: 16,
    fontWeight: '600',
  },
});
Paso 3.3: La Tarjeta de Tarea (src/components/TaskItem.js)
Este componente se encargará de renderizar de manera individual cada tarea que esté dentro de nuestro arreglo. Recibe tres propiedades (props):

task: El objeto de la tarea (contiene id, text y completed).

onToggleTask: Función para avisar que se presionó el checkbox.

onDeleteTask: Función para avisar que se quiere eliminar la tarea.

Cree el archivo e inserte el siguiente código:

JavaScript
import React from 'react';
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';

export const TaskItem = ({ task, onToggleTask, onDeleteTask }) => {
  return (
    <View style="{styles.taskCard}">
      <View style="{styles.leftRow}">
        
        
        <TouchableOpacity && onPress="{()" style="{[styles.checkbox," styles.checkboxCompleted]} task.completed> onToggleTask(task.id)}
        >
          {task.completed && <Text style="{styles.checkMark}">✓</Text>}
        </TouchableOpacity>
        
        
        <Text && style="{[styles.taskText," styles.taskTextCompleted]} task.completed>
          {task.text}
        </Text>
      </View>

      
      <TouchableOpacity onPress="{()" style="{styles.deleteButton}"> onDeleteTask(task.id)}>
        <Text style="{styles.deleteIcon}">🗑</Text>
      </TouchableOpacity>
    </View>
  );
};

const styles = StyleSheet.create({
  taskCard: {
    flexDirection: 'row',
    backgroundColor: '#FFFFFF',
    borderRadius: 12,
    padding: 16,
    marginBottom: 12,
    alignItems: 'center',
    justifyContent: 'space-between',
    borderWidth: 1,
    borderColor: '#F1F5F9',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.03,
    shadowRadius: 4,
    elevation: 1,
  },
  leftRow: {
    flexDirection: 'row',
    alignItems: 'center',
    flex: 1,
    paddingRight: 12,
  },
  checkbox: {
    width: 22,
    height: 22,
    borderWidth: 2,
    borderColor: '#94A3B8',
    borderRadius: 6,
    marginRight: 12,
    justifyContent: 'center',
    alignItems: 'center',
  },
  checkboxCompleted: {
    borderColor: '#1D4ED8',
    backgroundColor: '#1D4ED8',
  },
  checkMark: {
    color: '#FFFFFF',
    fontSize: 12,
    fontWeight: 'bold',
  },
  taskText: {
    fontSize: 15,
    color: '#334155',
    flex: 1,
  },
  taskTextCompleted: {
    textDecorationLine: 'line-through',
    color: '#94A3B8',
  },
  deleteButton: {
    backgroundColor: '#EF4444',
    width: 32,
    height: 32,
    borderRadius: 6,
    justifyContent: 'center',
    alignItems: 'center',
  },
  deleteIcon: {
    color: '#FFFFFF',
    fontSize: 14,
  },
});
🧠 Fase 4: El Cerebro de la Aplicación (App.js)
Aquí uniremos todas las piezas. En este archivo gestionaremos un arreglo de objetos (nuestro listado de tareas) usando useState. Además, implementaremos useEffect para cargar datos por defecto simulando una respuesta de base de datos externa apenas la app se monte en pantalla.

Abra su archivo App.js en la raíz del proyecto, borre lo que tenga, y escriba el siguiente código estructurado:

JavaScript
import React, { useState, useEffect } from 'react';
import { SafeAreaView, StyleSheet, Text, ScrollView, StatusBar } from 'react-native';

// Importación por desestructuración de nuestros componentes nombrados
import { Header } from './src/components/Header';
import { TaskInput } from './src/components/TaskInput';
import { TaskItem } from './src/components/TaskItem';

export const App = () => {
  // Definimos el estado global que almacenará el arreglo de tareas
  const [tasks, setTasks] = useState([]);

  // useEffect: Se ejecuta una única vez cuando el componente se dibuja por primera vez
  useEffect(() => {
    const initialTasks = [
      { id: '1', text: 'Finalize project proposal', completed: false },
      { id: '2', text: 'Call client about feedback', completed: false },
      { id: '3', text: 'Buy groceries for dinner', completed: false },
    ];
    setTasks(initialTasks);
  }, []); // El arreglo vacío [] asegura que solo se ejecute al montar la app

  // 1. AGREGAR TAREA (Manipulación de Arreglos: Operador Spread)
  const handleAddTask = (text) => {
    const newTask = {
      id: Date.now().toString(), // Genera un ID único basado en el tiempo actual
      text: text,
      completed: false,
    };
    // Creamos un nuevo arreglo colocando la nueva tarea al principio y esparciendo las anteriores
    setTasks([newTask, ...tasks]);
  };

  // 2. ALTERNAR ESTADO (Manipulación de Arreglos: Método .map)
  const handleToggleTask = (id) => {
    //recorremos el arreglo, modificamos únicamente la tarea que coincida con el ID y retornamos el resto intactas
    setTasks(
      tasks.map((task) =>
        task.id === id ? { ...task, completed: !task.completed } : task
      )
    );
  };

  // 3. ELIMINAR TAREA (Manipulación de Arreglos: Método .filter)
  const handleDeleteTask = (id) => {
    // Filtramos el arreglo para dejar por fuera el objeto que coincida con el ID seleccionado
    setTasks(tasks.filter((task) => task.id !== id));
  };

  // 4. CLASIFICACIÓN DINÁMICA
  // Filtramos en tiempo de ejecución las tareas según su estado de completado
  const activeTasks = tasks.filter((t) => !t.completed);
  const completedTasks = tasks.filter((t) => t.completed);

  return (
    <SafeAreaView style="{styles.container}">
      
      <StatusBar backgroundColor="#FFFFFF" barStyle="dark-content"/>
      
      <Header/>
      
      
      <ScrollView contentContainerStyle="{styles.scrollContainer}" showsVerticalScrollIndicator="{false}">
        
        
        <TaskInput onAddTask="{handleAddTask}"/>

        
        <Text style="{styles.sectionTitle}">Active Tasks ({activeTasks.length})</Text>
        {activeTasks.map((task) => (
          <TaskItem // React Requerido bucles elementos en identificar key="{task.id}" onDeleteTask="{handleDeleteTask}" onToggleTask="{handleToggleTask}" para por task="{task}" únicos/>
        ))}

        
        <Text 16 marginTop: style="{[styles.sectionTitle," { }]}>
          Completed Tasks ({completedTasks.length})
        </Text>
        {completedTasks.map((task) => (
          <TaskItem key="{task.id}" onDeleteTask="{handleDeleteTask}" onToggleTask="{handleToggleTask}" task="{task}"/>
        ))}
      </ScrollView>
    </SafeAreaView>
  );
};

// Requerido por el empaquetador Metro de Expo para levantar la app correctamente
export default App;

// Estilos globales de la aplicación
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F8FAFC', // Fondo gris claro idéntico al mockup
  },
  scrollContainer: {
    padding: 20,
  },
  sectionTitle: {
    fontSize: 16,
    fontWeight: '700',
    color: '#0F172A',
    marginBottom: 12,
  },
});
