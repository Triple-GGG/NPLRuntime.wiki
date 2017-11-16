The `NPLRuntimeState` holds an `NPLMessageQueue`, which is implemented by `boost::circular_buffer`.

We call the `NPLRuntimeState::Run()` method to enter a loop:

```c++
int NPL::CNPLRuntimeState::Run()
{
	NPLMessage_ptr msg;
	int nRes = 0;
	while (nRes != -1)
	{
		m_input_queue.wait_and_pop(msg);
		nRes = ProcessMsg(msg);
	}
	// ...
	return 0;
}
```

In this loop, we process each message in the `NPLMessageQueue` one time. If the `NPLMessageQueue` is empty, we wait for incoming messages.

## Processing Messages
