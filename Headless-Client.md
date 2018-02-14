# Introduction
A Headless Client can be used to run AI in our missions. That means the AI behavior will not be run on the server itself, outsourcing burdon to a seperate client. Due to the nature of the Patrol Script, it will still run over the server. In theory spawning AI on the Headless Client should also reduce the lag when AI gets spawned in, since spawning AI causes a spike due to all AI behavior being initialized as soon they get spawned in, causing a temporary server overload.

# Preparation
* Ensure using the newest composition with a Headless Client (Variable Name: HC).
* When using Triggers to spawn AI, either directly or over the Mission Manager, ensure to use a variable like phase which gets an new value assigned after one execute. Reason is in case the HC disconnects before the trigger gets triggered and reconnects after it triggered, it will execute the code again. This will lead to a double execute. The AI will be spawned on the server in absence of a Headless Client.
