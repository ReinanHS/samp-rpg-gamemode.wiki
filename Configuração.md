Você pode fazer algumas configurações para deixar o servidor de acordo com as suas necessidades. A primeira coisa que iremos fazer e modificar o arquivo [server.cfg](https://github.com/ReinanHS/samp-rpg-gamemode/blob/0.0.1/server.cfg) que contém as configurações básicas para o servidor:

```env
echo Executing Server Config...
lanmode 0
rcon_password admin
maxplayers 10
port 7777
hostname Skylandia Cidade Vida Real
gamemode0 main
filterscripts mapa
announce 0
chatlogging 0
weburl www.skylandia.github.io
onfoot_rate 40
incar_rate 40
weapon_rate 40
stream_distance 300.0
stream_rate 1000
maxnpc 0
logtimeformat [%H:%M:%S]
language Portugues - Brasil
plugins sscanf streamer
```

A primeira modificação que iremos fazer é alterar a senha do rcon. Recomendo colocar uma senha grande para quê hacks não consigam quebrar e invadir o seu servidor. Um exemplo seria:
`rcon_password mjn"qN)8pxGWI9Mq`

O `hostname` é o título do servidor que irá aparecer para todos os usuários na tela inicial do SA-MP. Nessa opção coloque o nome do seu servidor.

Caso você queira uma explicação detalhada para cada configuração que o SA-MP oferece recomendo dá uma olhada na [documentação oficial](https://wiki.sa-mp.com/).