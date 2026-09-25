
## Terms

- #### CPU Bound Operation
	-  A Program function/ operation that is using the CPU
	- Examples:
		- Sorting millions of records.
		- Image or video processing.
		- Machine learning model training.
		- Encryption and decryption.
		- Large mathematical computations.

- #### I/O Bound Operation
	- An operation / function in a program that is depending on the external operation 
	- CPU is mostly idle while waiting.
	- Examples:
		- Database queries.
		- Calling a REST API.
		- Reading or writing files.
		- Downloading data from the internet.
		- Waiting for Redis, Kafka, or another service.

- #### Event Loop
	- It is like a central execution device
	- Runs one task at a time
	- Handles switching between tasks when they pause ( await )
	- Tracks completed I/O operations
	- -The **Event Loop** is the core scheduler of an asynchronous application.
	- It continuously checks which tasks are ready to run.
	- It runs a task until it reaches an `await`.
	- When a task pauses, the event loop switches to another ready task.
	- It resumes paused tasks when the awaited I/O operation completes.
	- It enables concurrency on a single thread for I/O-bound operations.

- #### Tasks
	- A **Task** is a scheduled coroutine managed by the event loop.
	- A task wraps a coroutine and allows it to execute concurrently with other tasks.
	- Tasks are typically created using:
	    - `asyncio.create_task()`
	    - `asyncio.gather()`
    > **Note:** A task is **not just any function or event**. In `asyncio`, a Task is a specific object that wraps and schedules a coroutine.
	- `task = asyncio.create_task(fetch_data())`

- #### Coroutines
	- A **coroutine** is a special function that can pause and resume execution.
	- It is defined using the `async def` keyword.
	- Calling a coroutine **does not execute it immediately**.
	- Calling it returns a **coroutine object**.
	- The coroutine begins executing only when:
	    - it is `await`ed, or
	    - it is scheduled as a Task.
```python
async def fetch():
	...
	coro = fetch() # Creates coroutine object 
	await coro # Executes it
```

- #### await (Keyword)
	- Inside a coroutine we use the await keyword
	- "await" pauses the current function and gives control back to the Event loop
	- The Event Loop waits for the result
	- The Event Loop can then run other tasks while this one waits for the I/O
	- Once result is ready the Event  Loop resumes the remaining commands in the function
	-  `await` can only be used inside a coroutine.
	- It tells the event loop:
	     `"Pause this coroutine until the awaited operation completes."`
	- While this coroutine is paused, the event loop can execute other ready tasks.
	- Once the awaited operation completes, the event loop resumes execution from the next line.

```python
async def fetch():
    print("Start")

    await asyncio.sleep(2)

    print("Done")
```

```bash
# Execution
Start
↓
Pause at await
↓
Event loop runs other tasks
↓
2 seconds later
↓
Resume
↓
Done
```

- #### asyncio.run(main())
	-  This creates the Event Loop
	- Runs the main coroutine
	- Closes when the loop is finished

# NOTE:  Always use non - blocking async versions. Example: `await asyncio.sleep(5)` or `httpx.get()` 


## Concurrent Programming

- Suppose we have 3 functions
```python
func()
func2()
func3()
```
- In normal python procedural programming , first `func()` is completed and then `func2()` is executed and then `func3()`
- This will follow a path no matter how much time the first function takes to complete , even if it is waiting for outside operation to complete
- Now what if we want to start `func2()` instead of waiting `func()` to complete as they are separate tasks
- This is concurrent programming
- To implement this in python we need to use `asyncio` library

## `asyncio`

- The whole program wont be asynchronous ( or file ), the function we define will be asynchronous
- A function becomes Asynchronous with the key word `async`
- If we want a program to be asynchronous then we will define the main function as async
-  If we are calling an asynchronous function we need to do it with a **task**. We need to `await` or `asyncio.run()`
- `asyncio.run(main())`

- **CASE 1:**
	- "await" means that we will wait for this task to finish and until the call is finished, we are not going to do anyhting else
	- Hence the program becomes sync
```python
async def main():
	print("A")
	await asyncio.sleep(1)
	print("B)

asyncio.run(main())
```
- Output
```bash
A
B
```

- **CASE 2:**
	-  The below case is basically a normal sync function which is calling another function ( NO CONCURRENCY DONE )
```python
async def main():
    
    print("A")
    await other_function()
    print("B")


async def other_function():
    print("1")
    await asyncio.sleep(2)
    print("2")

await main() # asyncio.run(main())
```
- Output
```bash
A
1
2
B
```

- ##### To enable concurrency we need to Define the function as a task
- **CASE 3:** 
	- In the Below Code , the task gets automatically called when I/O is happening
	- BUT NOTE:  `async def main()` is the actual main program
	- Since After A , the second function is called , it does not wait for it to finish hence the after printing 1 , the program stops
	- The program never reaches till 2
```python
async def main():
    task = asyncio.create_task(other_function())
    print("A")
    print("B")

async def other_function():
    print("1")
    await asyncio.sleep(2)
    print("2")

asyncio.run(main())
```
- Output
```bash
A
B
1

Program over
```
- `await` task
```python
async def main():
    task = asyncio.create_task(other_function())
    print("A")
    print("B")
    await task

async def other_function():
    print("1")
    await asyncio.sleep(2)
    print("2")

asyncio.run(main())
```
- Output
```bash
A
B
1
2

Program over
```

- **CASE 4: ( async way )**
	- So proper async way
```python
async def main():
    task = asyncio.create_task(other_function())
    print("A")
    await asyncio.sleep(1)
    print("B")
    await task
    
async def other_function():
    print("1")
    await asyncio.sleep(2)
    print("2")

await main() # asyncio.run(main())
```
- Output
```bash
A
1
B
2
```

- CASE 5  ( Position of await is important)
	- The position of `await` is important
```python
async def main():
    task = asyncio.create_task(other_function())
    await task
    print("A")
    await asyncio.sleep(1)
    print("B")

async def other_function():
    print("1")
    await asyncio.sleep(2)
    print("2")

await main() # asyncio.run(main())
```
- Output
```bash
1
2
A
B
```

- **CASE 6**: Return Value
	-  Getting a Return Value
```python
async def main():
    task = asyncio.create_task(other_function())
    print("A")
    await asyncio.sleep(1)
    print("B")
    val = await task
    print(val)

async def other_function():
    print("1")
    await asyncio.sleep(2)
    print("2")
    return 10

asyncio.run(main())
```
- Output
```bash
A
1
B
2
10
```

- **CASE 7:** Order Matter
```python
async def main():
    task = asyncio.create_task(other_function())
    val = await task
    print("A")
    await asyncio.sleep(1)
    print("B")
    print(val)

async def other_function():
    print("1")
    await asyncio.sleep(2)
    print("2")
    return 10

asyncio.run(main())
```
- Output
```bash
1
2
A
B
10
```

