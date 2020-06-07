# DMA debugging under WinUAE

#### How to enable the DMA Debugger ?
- start WinUAE
- start the program you need to profile/debug
- Press `Shift F12`
- In the debugguer prompt, type `v -4`. The option range from 1 (nothing shows up?) to 4 where the debug display covers almost the entire screen
- entrer 'g' pour relancer le CPU
- Enjoy!

Le debugger affiche chaque cylce DMA/CPU ligne par ligne, à lire de gauche à droite.
Les codes couleurs [(tirés du source de WinUAE)](https://github.com/tonioni/WinUAE/blob/master/debug.cpp) sont les suivants :

![](https://raw.githubusercontent.com/ResistanceVault/rpage/master/docs/img/winuae-dma-debug.jpg)

La façon dont sont attribuées les priorités entre les differents chips et le 68000 est très bien détaillée ici :

[http://amigadev.elowar.com/read/ADCD_2.1/Hardware_Manual_guide/node012B.html](http://amigadev.elowar.com/read/ADCD_2.1/Hardware_Manual_guide/node012B.html)

.. et ici  :

[http://amigadev.elowar.com/read/ADCD_2.1/Hardware_Manual_guide/node02D4.html](http://amigadev.elowar.com/read/ADCD_2.1/Hardware_Manual_guide/node02D4.html)

SI j'ai du m'y reprendre à plusieurs fois pour vraiment comprendre, le **DMA Debugger** m'a vraiment bien aidé à visualiser le fonctionnement des priorités DMA.

- Disk DMA, audio DMA, display DMA, and sprite DMA all have the highest priority level
- 4 cycles for memory refresh
- 3 cycles for disk DMA
- 4 cycles for audio DMA (2 bytes per channel)
- 16 cycles for sprite DMA (2 words per channel)
- 80 cycles for bitplane DMA
- The lowest priorities are assigned to the blitter and the 68000, in that order. The blitter is given the higher priority because it performs (..) much faster than the 68000

En gros, plus il y'a de bitplanes à décoder, moins il y'a de cycles disponibles par ligne pour le blitter et le CPU.  L'overscan occupe ainsi un peu plus le DMA (le nombre de pixels par ligne à décoder est plus important) et à partir du 5eme bitplan (en 32 couleurs, donc), le CPU commence à rater des cycles au profit du DMA.

*"If the display contains four or fewer low resolution bitplanes, the 68000 can be granted alternate memory cycles (if it is ready to ask for the cycle and is the highest priority item at the time)."*

Le pire étant en Hires :

*" If you specify four high resolution bitplanes (640 pixels wide), bitplane DMA needs all of the available memory time slots during the display time (..).  This effectively locks out the 68000 (as well as the blitter or Copper) from any memory access during the display"*
