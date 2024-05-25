## 1. Data Race Condition

Una condición de carrera (data race condition) ocurre cuando dos o más hilos acceden a una variable compartida simultáneamente y al menos uno de ellos realiza una operación de escritura. Esto puede llevar a resultados impredecibles y errores difíciles de rastrear.

Cómo evitarlo:

Uso de Locks: Los bloqueos (threading.Lock) aseguran que solo un hilo puede acceder a una sección crítica del código a la vez.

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

2. Deadlock
Un interbloqueo (deadlock) ocurre cuando dos o más hilos se bloquean mutuamente, esperando que el otro libere un recurso que poseen, causando que ninguno de los hilos pueda proceder.

Cómo evitarlo:

Orden Consistente: Asegurarse de que todos los hilos adquieran los bloqueos en el mismo orden.

Uso de tryLock: Intentar adquirir el bloqueo y proceder solo si se obtiene.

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

3. Livelock
Un livelock ocurre cuando dos o más hilos siguen cambiando de estado en respuesta a los cambios del otro hilo, pero ninguno puede progresar.

Cómo evitarlo:

Condiciones de Salida: Asegurarse de que los hilos no entren en un ciclo infinito de reintentos.

Temporizadores y Retardos: Usar tiempos de espera y retrasos aleatorios para romper los ciclos de livelock.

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