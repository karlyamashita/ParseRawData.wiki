# Welcome to the ParseRawData wiki!

This project is based off an ST user having issues with parsing raw data at this forum https://community.st.com/t5/stm32-mcus-products/parsing-raw-data/td-p/660080

The user tested his code in an online compiler and ran it. He got his output as shown.

```
Response begin
Measuring...
Receiving measurement responses:
1. da7F85F3Fu ba48D503Dp 10 288 
2. da7F9234Bu ba4E2C324p 10 288 
3. da806EC24u baAE16C6Dp 10 288 
4. da807B031u baB360495p 10 288 
Measurement completed.
4 data point(s) received.
```

However when the user ported the code over to an STM32 microcontroller, he ended up getting this as an output

```
Response begin
              e!0006Receiving measurement responses:
                                                    1.
```

In his callback he is receiving every string into one buffer but it interrupt on 1 byte at a time which causes an issue in his main while loop.
```
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{

  if (huart->Instance == USART3)  // check if it's USART3 interrupt
  {
    RX_Buffer[RX_Counter++] = RX_Data[0];  // Store received data in buffer
    HAL_UART_Receive_IT(huart, RX_Data, 1); // Ready to receive next byte
  }

}
```

In his while loop he is already checking the first character received which is "e" so he parses that correctly. But then all hell breaks loose after that.

```
while (1)
  {
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
 
	  char *token;
          char msg[100];
	      token = strtok(RX_Buffer, "\n");

	      while (token != NULL) {
	          if (strcmp(token, "e") == 0) {
	              sprintf(msg, "Response begin\n");
	              HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), HAL_MAX_DELAY);
	          } else if (token[0] == 'M') {
	              sprintf(msg, "Measuring...\n");
	              HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), HAL_MAX_DELAY);
	              package_nr = 0;
	          } else if (token[0] == 'P') {
	              if (package_nr++ == 0) {
	                  sprintf(msg, "Receiving measurement responses:");
	                  HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), HAL_MAX_DELAY);
	              }
	              sprintf(msg, "\n%d. ", package_nr);
	              HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), HAL_MAX_DELAY);
	              char *P = strchr(token, 'P');
	              char *packageLine = P + 1;
	              char *running = packageLine;
	              char *param;
	              while ((param = strtok_r(running, ";,", &running)) != NULL) {
	                  if (strlen(param) == 0) {
	                      continue;
	                  }
	                  char paramIdentifier[3];
	                  char paramValue[10];
	                  strncpy(paramIdentifier, param, 2);
	                  paramIdentifier[2] = '\0';
	                  strncpy(paramValue, param + 2, 9);
	                  paramValue[9] = '\0';
	                  sprintf(msg, "%s%s ", paramIdentifier, paramValue);
	                  HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), HAL_MAX_DELAY);
	              }
	          } else if (strcmp(token, "*") == 0) {
	              sprintf(msg, "\nMeasurement completed.\n");
	              HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), HAL_MAX_DELAY);
	              sprintf(msg, "%d data point(s) received.\n", package_nr);
	              HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), HAL_MAX_DELAY);
	          } else {
	              sprintf(msg, "%s", token);
	              HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), HAL_MAX_DELAY);
	          }
	          token = strtok(NULL, "\n");
	      }
	      return 0;


	}
```

### Implementing a ring buffer
This project uses a ring buffer that separates each string into it's own message queue so it's easier to parse.
I receive 1 byte at a time but I also look for the LineFeed so I increment my ring buffer pointer which indicates there is a complete message to be parsed. 

```
void UART_AddByteToBuffer(UartBufferStruct *msg)
{
	if(msg->rx.uartType == UART_ASCII)
	{
		msg->rx.queue[msg->rx.ptr.index_IN].data[msg->rx.bytePtr.index_IN] = msg->rx.irqByte; // save byte to current queue
		RingBuff_Ptr_Input(&msg->rx.bytePtr, UART_RX_BYTE_BUFFER_SIZE); // increment byte pointer
		if(msg->rx.irqByte == '\n') // check for LF
		{
			msg->rx.queue[msg->rx.ptr.index_IN].data[msg->rx.bytePtr.index_IN] = 0; // add null
			msg->rx.queue[msg->rx.ptr.index_IN].size = msg->rx.bytePtr.index_IN; // save size
			RingBuff_Ptr_Input(&msg->rx.ptr, UART_RX_MESSAGE_QUEUE_SIZE); // increment queue index
			RingBuff_Ptr_Reset(&msg->rx.bytePtr); // reset byte pointer
		}
	}
```


In my main while loop I call the function **UART_Parse**. I then call **UART_RxMessagePending** which checks for new messages in the queue buffer. If it returns true then I can parse that 1 message. I use "ptr" to point to the correct queue for parsing. I do the same checks as the user. But when I encounter "P", I use **strtok_r** afterwards to get each value in between the delimiter very easily. Then it is easy to print the string just as the user wanted to show on the screen output. 
```
void UART_Parse(UartBufferStruct *msg)
{
	char *ptr;
	char *token;
	char *token2;
	char *token3;
	char *token4;
	char *rest;
	static int package_nr = 0;
	char str[UART_TX_BYTE_BUFFER_SIZE] = {0};

	if(UART_RxMessagePending(msg))
	{
		ptr = (char*)msg->rx.msgToParse->data;

		if(strncmp(ptr, "e", strlen("e")) == 0)
		{
			NotifyUser(&uart1_msg, "Response begin", true);
		}
		else if(strncmp(ptr, "M", strlen("M")) == 0)
		{
			NotifyUser(&uart1_msg, "Measuring...", true);
		}
		else if(strncmp(ptr, "P", strlen("P")) == 0)
		{
			rest = ptr;
			token = strtok_r(rest, ";", &rest);
			token2 = strtok_r(rest, ",", &rest);
			token3 = strtok_r(rest, ",", &rest);
			token4 = strtok_r(rest, "\n", &rest);

			if (package_nr++ == 0)
			{
				NotifyUser(&uart1_msg, "Receiving measurement responses:", true);
			}
			sprintf(str, "%d. %s %s %s %s", package_nr, token, token2, token3, token4);
			NotifyUser(&uart1_msg, str, true);
		}
		else if(strncmp(ptr, "*", strlen("*")) == 0)
		{
			NotifyUser(&uart1_msg, "Measurement completed.", true);
			sprintf(str, "%d data point(s) received.", package_nr);
			NotifyUser(&uart1_msg, str, true);
			package_nr = 0;
		}
		else
		{

		}
	}
}
```

Here is Docklight showing the text being sent to the STM32 and what it prints back\
![image](https://github.com/karlyamashita/ParseRawData/assets/344712/bad92750-798e-4df7-952b-fc243604327c)
