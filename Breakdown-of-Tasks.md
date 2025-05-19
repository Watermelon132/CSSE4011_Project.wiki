## PC
* Test basic interface with Spotify API
* Create custom UI that interacts with the API (able to play, pause, and other commands)

## Base node
### Speaker (Arthur)
* Connect with speaker and play locally stored songs
* Connect to PC through USB and play streamed data through speaker
### Commands processing and relaying to PC
* Send test commands to PC (to simulate commands from the other nodes) to interact with the UI
* Connect to ultrasonic node and get data
* Process the data (need some toggling algorithm)
* Test pause\play functionality with the data
* Connect to controller node and get data
* Use simple if statements to test functionality (if x = 10, then play next song)
* Implement ML to categorise movements
> * Collect training data (50 data sets per movement)
> * Test if model can correctly categorise 
### Processes
* Implement real-time threads for speaker and BLE receiving

## Controller node
* Get the accelerometer working and output accurate data
* Get the buttons working with debouncing (both rising and falling edge)
* Categorise the command base on length of button hold
> * After some time limit of button hold, it goes to volume command
* For playback commands, create BLE packet with accelerometer data collected during button hold
* Send and receive BLE packet at base node
* For volume mode, do continuous BLE broadcasting

## Ultrasonic node
* Get the ultrasonic working
* Broadcast BLE of the pause/play state constantly
* Implement real-time threads for ultrasonic reading and BLE advertising


