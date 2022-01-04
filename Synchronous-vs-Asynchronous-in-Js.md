Synchronous execution usually refers to code executing in sequence. Asynchronous execution refers to execution that doesn't run in the sequence it appears in the code. In the following example, the synchronous operation causes the alerts to fire in sequence. In the async operation, while alert(2) appears to execute second, it doesn't.

# **Synchronous: 1,2,3**

`alert(1);`

`alert(2);`

`alert(3);`

# **Asynchronous: 1,3,2**

`alert(1);`

`setTimeout(() => alert(2), 0);`

`alert(3);`

