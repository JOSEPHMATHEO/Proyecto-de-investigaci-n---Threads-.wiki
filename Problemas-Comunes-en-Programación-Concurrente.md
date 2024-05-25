## 1. Data Race Condition

Una condición de carrera ocurre cuando dos o más hilos acceden a una variable compartida simultáneamente y al menos uno de ellos realiza una operación de escritura. Esto puede llevar a resultados impredecibles y errores difíciles de rastrear.

Cómo evitarlo: Uso de Locks
Los bloqueos (threading.Lock) aseguran que solo un hilo puede acceder a una sección crítica del código a la vez.

```python
import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter
    with lock:
        counter += 1

threads = []
for _ in range(100):
    thread = threading.Thread(target=increment)
    thread.start()
    threads.append(thread)

for thread in threads:
    thread.join()
```

En este ejemplo, el lock asegura que solo un hilo puede incrementar el contador a la vez, evitando condiciones de carrera.

## 2. Deadlock
Un interbloqueo ocurre cuando dos o más hilos se bloquean mutuamente, esperando que el otro libere un recurso que poseen, causando que ninguno de los hilos pueda proceder.

Cómo evitarlo: Orden Consistente y Uso de tryLock

Asegurarse de que todos los hilos adquieran los bloqueos en el mismo orden y utilizar tryLock para intentar adquirir el bloqueo y proceder solo si se obtiene.

```python
import threading

lock1 = threading.Lock()
lock2 = threading.Lock()

def thread1():
    with lock1:
        with lock2:
            print("Thread 1 acquired both locks")

def thread2():
    with lock2:
        with lock1:
            print("Thread 2 acquired both locks")

t1 = threading.Thread(target=thread1)
t2 = threading.Thread(target=thread2)
t1.start()
t2.start()
t1.join()
t2.join()
```

## 3. Livelock

Un livelock ocurre cuando dos o más hilos siguen cambiando de estado en respuesta a los cambios del otro hilo, pero ninguno puede progresar.

Cómo evitarlo: 

Condiciones de Salida y Temporizadores

Asegurarse de que los hilos no entren en un ciclo infinito de reintentos y usar tiempos de espera y retrasos aleatorios para romper los ciclos de livelock.

```python
import threading
import time
import random

class Philosopher(threading.Thread):
    def __init__(self, name, left_fork, right_fork):
        threading.Thread.__init__(self)
        self.name = name
        self.left_fork = left_fork
        self.right_fork = right_fork

    def run(self):
        while True:
            time.sleep(random.uniform(0.1, 1))
            self.dine()

    def dine(self):
        fork1, fork2 = self.left_fork, self.right_fork
        while True:
            fork1.acquire()
            acquired = fork2.acquire(False)
            if acquired:
                break
            fork1.release()
            time.sleep(random.uniform(0.1, 1))
        print(f"{self.name} is eating")
        time.sleep(random.uniform(0.1, 1))
        fork1.release()
        fork2.release()

forks = [threading.Lock() for _ in range(5)]
names = ['Philosopher {}'.format(i) for i in range(5)]
philosophers = [Philosopher(names[i], forks[i % 5], forks[(i + 1) % 5]) for i in range(5)]

for p in philosophers:
    p.start()
```

## 4. Resource Starvation
La inanición de recursos ocurre cuando ciertos hilos no pueden acceder a los recursos necesarios para continuar su ejecución porque otros hilos los monopolizan.

Cómo evitarlo: 

Uso de Pools de Hilos

Asegurarse de que los recursos se distribuyan de manera justa utilizando un pool de hilos.

from concurrent.futures import ThreadPoolExecutor

```python
import time

def task(name):
    print(f"Task {name} is starting")
    time.sleep(2)
    print(f"Task {name} is completed")

with ThreadPoolExecutor(max_workers=2) as executor:
    for i in range(5):
        executor.submit(task, i)
```

## 5. Priority Inversion

La inversión de prioridad ocurre cuando un hilo de baja prioridad mantiene un recurso necesario por un hilo de alta prioridad, causando que el hilo de alta prioridad se bloquee mientras espera.

Cómo evitarlo: 

Diseñar Cuidadosamente el Sistema

Python no tiene soporte nativo para la herencia de prioridad, por lo que se deben implementar soluciones de diseño cuidadoso para mitigar el problema, como evitar que los hilos de baja prioridad mantengan recursos críticos por períodos prolongados.