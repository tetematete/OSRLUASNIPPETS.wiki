# CM Lobby Server Tutorial
!!Full credit to @[JanuarySnow](https://github.com/JanuarySnow) for figuring out the format for me 😁  

Here's how to set up a lobby server to compile your own listing like the one below.

It's a great way for server/league admins to compile all their servers in one place, or even for everyday users to organize their server list.

<img height="500" alt="image" src="https://github.com/user-attachments/assets/1ff10d50-4a90-45be-89a5-cbaa33fee411" />

## Walkthrough
- First you need a .json list of the servers you want to add, formatted like so:
```json
[
  {"ip": "[SERVER IP]", "cport":[SERVER HTTP PORT], "name": [PLACEHOLDER NAME]},
  {"ip": "[SERVER2 IP]", "cport":[SERVER2 HTTP PORT], "name": [PLACEHOLDER NAME2]},
]
```  
- Whatever you put as the name will show up when the server is offline. If the server is online and CM integrated, the name and other info will be requested through the provided address.

- Once you have that, you need to host it somewhere with a raw link. I used [Github Gist](https://gist.github.com/)

- Create a secret gist with the name `lobby.json`, and add your server info as shown above.

- if you don't plan on changing the list, just copy the raw link. To have one that can follow gist updates, use a url in this format:
`https://gist.githubusercontent.com/[username]/[gist_id]/raw`

- Once you have your link, open CM and head to `Settings > Content Manager > Online > Lobby Servers` and click Add Lobby.

    <img  height="100" alt="image" src="https://github.com/user-attachments/assets/76b42ee0-5b0e-496d-9c1c-d02085f00d4c" />

- Give your lobby a name and a description, and you're done! You can select the lobby and click "Share Lobby" to get a shareable uri for people to quickly add your lobby to their CM.
