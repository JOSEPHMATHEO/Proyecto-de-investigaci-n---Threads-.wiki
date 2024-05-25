Python ofrece varias formas de implementar la concurrencia, incluyendo:
* threads
* multiprocessing
* asyncio

Ademas de incluir bibliotecas de alto nivel como concurrent.futures.

## 1. Threads


El módulo threading en Python permite la creación de hilos de ejecución dentro de un único proceso. Aunque similar al modelo de hilos de Java, debido al Global Interpreter Lock (GIL) de Python, el verdadero paralelismo no se puede lograr con threads.

'''python

import threading

def print_numbers():
    for i in range(10):
        print(i)

thread = threading.Thread(target=print_numbers)
thread.start()
thread.join()

'''

## 2. Multiprocessing
El módulo multiprocessing permite la creación de procesos independientes, cada uno con su propio espacio de memoria, lo que evita las limitaciones del GIL y permite un verdadero paralelismo.

'''python

from multiprocessing import Process

def print_numbers():
    for i in range(10):
        print(i)

process = Process(target=print_numbers)
process.start()
process.join()

'''

## 3. Asyncio
El módulo asyncio proporciona soporte para la programación asíncrona, usando corutinas que permiten la concurrencia sin multihilo o multiprocesamiento.

'''python

import asyncio

async def print_numbers():
    for i in range(10):
        print(i)
        await asyncio.sleep(1)

asyncio.run(print_numbers())

'''