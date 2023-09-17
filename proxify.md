proxify is the communication wrapper that Sheetable uses to connect its
components. It is quite similar to [comlink](https://github.com/GoogleChromeLabs/comlink)
but simplified to allow only function and method calls. This is a useful
limitation when communicating with untrusted contexts.

Few users will need to use proxify directly. It is included here because
the unboxed module internally depends on it.

## Example usage:
```javascript
import { proxify, unproxify, transfer } from '@sheetable/lib/proxify.js';

const receiver = {
  foo(message) {
    console.log(message);
    return 42;
  }
}

const { port1, port2 } = new MessageChannel();

// Either port1 or port2 (or both) could be transferred to a
// different context via postMessage() or with proxify itself.

// Associate one port with the function or object to proxy.
proxify(port1, receiver);

// Create the proxy with the other port.
const proxy = proxify(port2);

// Calls on the proxy return a Promise for the result.
proxy.foo('Hello, world!').then(function(result) {
  // result is 42
});

// Use transfer() to pass a transferable argument or
// return value.
const a = new Uint8Array([1, 2, 3]);
proxy.foo(transfer(a, a.buffer));

// Either side can terminate the connection.
unproxify(port1);
unproxify(proxy);

```
