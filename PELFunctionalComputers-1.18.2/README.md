# PELChaosAudio

Resource pack minimo para sons e modelos customizados do PEL.

Este build tambem inclui os modelos e texturas do Functional Computers para
lectern e end portal frame. A estrutura final e destinada ao Minecraft 1.18.2.

## Audio do Modo Caos

Coloque o audio em:

```text
resourcepack/PELChaosAudio/assets/pel/sounds/authentic/chegou.ogg
```

O som registrado e:

```text
pel:authentic_event
pel.authentic_event
```

Observacao: Minecraft Java usa `.ogg` em resource packs, nao `.mp3`. Se voce tem MP3, converta para OGG antes de colocar aqui.

## Efeitos de Vitoria

Modelos usados pelo plugin:

```text
OVNI:            ENDER_EYE    custom_model_data 19001
Meteoro:         FIRE_CHARGE  custom_model_data 19003
```

Portal da Fuga nao usa modelo customizado. Ele fica so com particulas.

Arquivos de modelo:

```text
assets/pel/models/item/victory/ufo.json
assets/pel/models/item/victory/meteor.json
```

Audios opcionais:

```text
assets/pel/sounds/victory/ovni.ogg
assets/pel/sounds/victory/portal_fuga.ogg
assets/pel/sounds/victory/meteoro.ogg
```

Sons registrados:

```text
pel.victory.ovni
pel.victory.portal_fuga
pel.victory.meteoro
```

Se remover esses modelos do resource pack, o plugin volta a mostrar os itens vanilla, mas os efeitos continuam funcionando.

## Efeitos de Abate

Modelos usados pelo plugin:

```text
Passe de Magica: STICK custom_model_data 19101
```

Arquivos de modelo:

```text
assets/pel/models/item/death/magic_hat.json
```
