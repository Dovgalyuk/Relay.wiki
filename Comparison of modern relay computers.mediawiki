{| class="wikitable" style="width:70%"
!style="width:10%" |
!style="width:10%" | [https://sourceforge.net/p/relay A fistful of relays]
!style="width:10%" | Harry Porter's
!style="width:10%" | [http://www.electronixandmore.com/projects/relaycomputertwo/index.html Relay computer two]
!style="width:10%" | RC-3
!style="width:10%" | Simon
!style="width:10%" | [http://www.nablaman.com/relay Zusie]
!style="width:10%" | [http://www.northdownfarm.co.uk/rory/tim/tim-8.htm TIM]
!style="width:10%" | [http://www.ostracodfiles.com/ostracod/relay.html DUO 14 Premium]
!style="width:10%" | [http://relaysbc.sourceforge.net/ Relay computer "trainer"]
!style="width:10%" | [http://isquared.weebly.com/ i² 8-Bit Relay Computer]
!style="width:10%" | [http://www.relaiscomputer.de/ Kilian Leonhardt's]
!style="width:10%" | [http://www.schlaefendorf.de/relaisrechner/dokumentation/index.html Der Relaisrechner]
|-
!Component!!colspan=12|Used number of relays
|-
|ALU                 ||88||58 ||50||64|| || ||12 || || || || ||
|-
|Registers           ||96(*)||126||55||106|| || || || || || || ||
|-
|PC unit             ||??||108||80||104|| || || || || || || ||
|-
|Sequencer           ||??|| 35||16||44|| || || || || - || || ||
|-
|Instruction decoder ||??|| 50||60||48|| || || || || || || ||
|-
|Memory unit         ||??|| 37||20||44|| || || || || - || || ||
|-
|Total               ||??||415||281||418||80|| ||152 || 55 || 83 || ~300 || 1500 ||
|-
! !!colspan=12|Registers
|-
|Data storage||8 8-bit (*)||8 8-bit||3 8-bit||8 8-bit||12 2-bit||3 8-bit ||5 8-bit || || || 3 8-bit || || 8 8-bit
|-
|ALU input/output||8 8-bit (*)||4 8-bit||3 8-bit||4 8-bit||6 2-bit||3 8-bit || || || || 2 8-bit || || 8 8-bit
|-
|Memory pointer||2 12-bit (*)||1 16-bit||-||1 16-bit|| - ||2 12-bit || || || || || || 8 8-bit
|-
|Other registers||-||1 16-bit||-||1 16-bit||11 2-bit||1 12-bit || ||3-bit PC || 8-bit PC, 1-bit carry, 4-bit output || || || 12-bit PC
|-
|Total ||8 8-bit (*)||8 8-bit||3 8-bit||8 8-bit||15 2-bit||3 8-bit, 3 12-bit || 5 8-bit || || 3 || 3 8-bit || 16 11-bit || 8 8-bit, 12-bit PC, 8-bit shadow ALU output
|-
|Shadow registers||1 8-bit||1 16-bit||1 16-bit||1 16-bit||2 2-bit|| || || || || || || 1 8-bit ALU output
|-
! !!colspan=12|Instructions
|-
| Instruction width, bits || 16(*) ||  ||  ||  ||  ||  ||  || 6 || 32 || 8/16 || 18 || 16
|-
| Total || ?? || 19 || 15 || 23 || 9 || 34 || 16 || 3 || 31 || 15 || 13 || ??
|-
! !!colspan=12|Memory
|-
| Address bus width || 12 program + 12 data (*) || 16 program/data || 16 program/data || 16 program/data || - || 16 program/data || 4 data (12 bytes of memory on capacitors) + 4 program (16 bytes on dip switches) || 3 program + 2 data || 8 program + 8 data || 8 program + 8 data || 11 program || 12 program, 9 data, 8 IO
|-
| Installed memory ||  ||  ||  ||  ||  ||  ||  ||  ||  || || ||
|-
! !!colspan=12|Peripheral devices
|-
|}
(*) projected

PC unit includes PC register, PC incrementer, jump register, instruction register.
