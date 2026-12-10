[[Rhygen Firmware]]

We have an issue in the write function of the UART pal - `stm32_uart_write`. We are crating a local variable called `next_byte`, popping the ringbuffer's data into it, and sending it over to the interrupting function. The issue with that is that this can lead to dangling pointers.

We have all UART interrupts at the same priority level. Say that the modem, at UART_4, sends something. It is copied to the next_byte and the address of it is sent to the HAL_Transmit_IT function. The value stored at `next_byte` is read much later, in the HAL call. Now, if another instance of UART, calls the same function, and overwrites the data that is stored at the address of `next_byte` WHILE the first transmit is being processed, this shall lead to a disaster, since that transmit shall have unintended data. 

The fix - give each UART instance it's own `next_byte` pointer, in it's own structure. So that when the first interrupt is being processed, the second call shall pass over a different address, filled with it's own data. 

![[UART_Local_Pointer_Bug.excalidraw]]