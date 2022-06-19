
# MI BAND

[How to create your own app to connect with Mi Band](https://medium.com/@jjoao.vitor/how-to-create-your-own-app-to-connect-with-mi-band-524a439ac71a)

### MI BAND AUTHENTIFICATION
```javascript
manager.startDeviceScan(null, null, async(error, newDevice) => {
		if (error) {				
			console.log(error);
			return
		}						
		console.log(newDevice) //You can log every device found and search for your device		
});
```

Authenticating with MiBand
Finally, this is not the last part, but it’s the most difficult and important one, here I will explain how you can authenticate with Miband, without this part, after you connect with the band, it will disconnect in 30 seconds.

Here’s the authentication steps I found on Andrey’s article

- Setting on auth notifications (to get a response) by sending 2 bytes request \x01\x00 to the Des.
- Send 16 bytes encryption key to the Char with a command and appending to it 2 bytes \x01\x00 + KEY.
- Requesting random key from the device with a command by sending 2 bytes \x02\x00 to the Char.
- Getting random key from the device response (last 16 bytes).
- Encrypting this random number with our 16 bytes key using the AES/ECB/NoPadding encryption algorithm (from Crypto.Cipher import AES) and send it back to the Char (\x03\x00 + encoded data)

```javascript
export const connectToDevice = async(selectedDeviceId,manager,resultFunction) => {	

	manager.stopDeviceScan(), // Since we found the desired device, we stop scanning for devices
	manager.connectToDevice(selectedDeviceId).then(async(device)=>{	//Now we connect to the device

		await device.discoverAllServicesAndCharacteristics() //Before doing anything, we need to discover the device's services and characteristics
		let bluetoothKey = await store.getState().unitInfo.bluetoothKey	// This is my 16 bytes key

		device.writeCharacteristicWithoutResponseForService('0000fee1-0000-1000-8000-00805f9b34fb','00000009-0000-3512-2118-0009af100700',btoa('\x01\x00'))	// STEP 1 ------ we send \x01\x00, converted to base64
		.catch((e)=>{
			console.log(e);
		})
            
        //Now, we monitor this characteristic, waiting for responses and dealing with them, but Step 2 is below this, because we need to be watching his response
		device.monitorCharacteristicForService('0000fee1-0000-1000-8000-00805f9b34fb', '00000009-0000-3512-2118-0009af100700', (error, characteristic) => {	
			if(error){
				console.log(error);								
			}
			if(characteristic!= null){						
				console.log(characteristic)	
				if(characteristic.value == 'EAEB'){         // EAEB means that the band received the key, so we move to the next step and request the band's key
					requestKey(device)					
				}
				else if(characteristic.value == 'EAEC'){    // EAEC means the user didn't confirmed the pairing on the band
					resultFunction(false)
				}
				else if(characteristic.value == 'EAMB'){	// EAMB means the pairing ocurred with success
					resultFunction(device)  // SUCCESS ------ We store the device object for further use
				}
				else if (characteristic.value == 'EAME'){   // Some error ocurred
					device.cancelConnection()
				}
				else{ // STEP 4 ------ Happens when the band sends the key we requested
					sendEncryptedKey(characteristic,bluetoothKey,device)
				}
			}
		})				
				
		let connectionKey = concatArrayAndCommand([1,8],base64ToArrayBuffer(bluetoothKey))				
		device.writeCharacteristicWithoutResponseForService('0000fee1-0000-1000-8000-00805f9b34fb','00000009-0000-3512-2118-0009af100700',arrayToBase64(connectionKey)) // STEP 2 ------ We send \x01\x00 + our key on base64
		.catch((e)=>{
			console.log(e);
		})
		
	}, error => {
		console.log(error)
		resultFunction(false)
	})	
}

const requestKey = (device) =>{ //STEP 3 ------ Requesting band's key, will be watched by our monitor

	device.writeCharacteristicWithoutResponseForService('0000fee1-0000-1000-8000-00805f9b34fb','00000009-0000-3512-2118-0009af100700',btoa('\x02\x00'))		
		.catch((e)=>{
			console.log(e);
		})

}

const sendEncryptedKey = async(characteristic,bluetoothKey,device) => { // STEP 5 ------ One of the most difficult ones, encrypting the band's key, using our key
	let receivedKey = characteristic.value.substring(4) // First we remove the first 4 digits, other result code from the band

	var receivedKeyInBytes = base64ToArrayBuffer(receivedKey)
	var bluetoothKeyInBytes = base64ToArrayBuffer(bluetoothKey)
	
	let encryptor = new aesjs.ModeOfOperation.ecb(bluetoothKeyInBytes);
	let encryptedKeyInBytes = encryptor.encrypt(receivedKeyInBytes);
	let finalValue = concatArrayAndCommand([3,0],encryptedKeyInBytes)

    // After encrypting, we send \x03\x00 + the encoded key 

	device.writeCharacteristicWithoutResponseForService('0000fee1-0000-1000-8000-00805f9b34fb','00000009-0000-3512-2118-0009af100700',arrayToBase64(finalValue))
	.catch((e)=>{
		console.log(e)
	})
}

```


## Sending messages to your band

Notifications on the band looks like this, a bunch of “Sent Write Command”, the number of characters the band can receive is limited, so it splits the message, that is “Robson Pereira enviou uma solicitação de amizade para você”, with Facebook as title.

Here are the five write commands:

00 00 00 fa 0010 01 03 46 61 63 65 62 6f 6f 6b 00 52 6f 62 73 6f

00 40 01 6e 0010 20 50 65 72 65 69 72 61 20 65 6e 76 69 6f 75 20

00 40 02 75 0010 6d 61 20 73 6f 6c 69 63 69 74 61 c3 a7 c3 a3 6f

00 40 03 20 0010 64 65 20 61 6d 69 7a 61 64 65 20 70 61 72 61 20

00 80 04 76 0010 6f 63 c3 aa 2e 00 46 61 63 65 62 6f 6f 6b 00

What does these numbers have in common? Yes, they have some characters that tells the band it’s a notification, and have one number that tells which part of the notification it is, so the band can organize the pieces and show the wanted message.

The first bold digit, tells wheter it’s the beginning of the notification “00”, the middle “40” or the end “80”.

Other thing is, as I observed, the messages always have a : character to say things like “My app says: message”, it’s a 0 on ASCII.

And the title is wrapped by two 0s on ASCII, on the end of the message

I believe there’s a way to do this in a different way, but this met my requirements

After realizing this things, and the size limit, it gets a little easier to send the message:

```javascript
export const sendMessage = async(device,message) => {	
	var name = stringToASCII(message)	
	const title = stringToASCII('Title of message')	
	var messageASC = stringToASCII('My app says')	
	messageASC = concatArrays(messageASC,[0,32])    //Here it puts ": "	
	messageASC = concatArrays(messageASC,name)	// My message
	messageASC = concatArrays([0,0,250,1,3],messageASC)	//Adding a few characters needed
	messageASC = concatArrays(messageASC,[0])	// 0 before title
	messageASC = concatArrays(messageASC,title)	// title
	messageASC = concatArrays(messageASC,[0]) // 0 after title	
		
	var iterator=0, counter = 0;	
	let messagePart;
	while( iterator < messageASC.length){   // It's breaking the message in pieces, so the band can receive them
		if(counter == 0){	
			if(messageASC.length - iterator > 19){	
				messagePart = concatArrays([0],messageASC.slice(iterator,iterator+19))	
				await device.writeCharacteristicWithoutResponseForService('0000fee0-0000-1000-8000-00805f9b34fb','00000020-0000-3512-2118-0009af100700',arrayToBase64(messagePart))	
				iterator +=19	
			}	
			else{	
				messagePart = concatArrays([0],messageASC.slice(iterator))	
				await device.writeCharacteristicWithoutResponseForService('0000fee0-0000-1000-8000-00805f9b34fb','00000020-0000-3512-2118-0009af100700',arrayToBase64(messagePart))	
				iterator = messageASC.length	
			}	
		}	
		else {	
			if(messageASC.length - iterator > 17){				
				messagePart = concatArrays([0,64,counter],messageASC.slice(iterator,iterator+17))	
				await device.writeCharacteristicWithoutResponseForService('0000fee0-0000-1000-8000-00805f9b34fb','00000020-0000-3512-2118-0009af100700',arrayToBase64(messagePart))	
				iterator +=17	
			}	
			else{	
				messagePart = concatArrays([0,128,counter],messageASC.slice(iterator))	
				await device.writeCharacteristicWithoutResponseForService('0000fee0-0000-1000-8000-00805f9b34fb','00000020-0000-3512-2118-0009af100700',arrayToBase64(messagePart))	
				iterator = messageASC.length	
			}	
		}	
			
		counter++	
	}	
}

```
