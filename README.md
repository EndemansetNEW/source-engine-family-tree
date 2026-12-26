please watch this in https://github.com/EndemansetNEW/source-engine-family-tree/blob/main/README.md / download and read using your local text editor in landscape mode
```text
                 ┌─> Xash3D / FWGS (OpenSrc GoldSrc)
                 ├─> Svengine (Sven Co-op)
                 ├─> CS Neo (Arcade) / CS Online / CS Nexon
                 ├─> 007: Nightfire (PC) / Gunman / Cry of Fear
                 ├─> GoldSrc Console Ports (PS2 / Decay, Cancelled Dreamcast)
                 │
Quake ─> GoldSrc ┴─> Source 2000–03 (SIGGRAPH/E3 Demos; video only — see Source 2003 for game(s)/for video, see youtube.com/@Valve)
                     ├─> Source 2003 (HL2 Leak; Bloodlines)
                     ├─> Source 2004 (HL2, CS:S, HL2:DM, HLDM:S, HL:S, DoD:S; Minh Le's CS2; ...)
                     ├─> Source 2005 Console (HL2 Original Xbox — 64 MB)
                     v
               Source 2006 / SDK 2006 (Ep1, Lost Coast; GMod 1–10 pre-08; The Ship, Dark Messiah; ...)
                    ├─> HL2: Survivor (2006 Taito Type X+ Arcade)
                    ├─> Vindictus
                    v
               Orange Box / Source 2007 (Ep2, Portal, TF2; GMod 10; X360/PS3; SFM (pre Public Beta/Leak); Return to Ravenholm; CS:S Xbox 360 Port (CS:GO before CS:GO);  ...)
                    ├─> HL2: Ep3 Prototypes (Weaponizer / Steam2 Leak)          ┌───────────────> Alien Swarm: Reactive Drop
          ┌─────────┴─────────────────────────────┬─────────> SFM (Public Beta) │
          v                                       v                             │                                                                                                        
Source 2009 / Source MP                      L4D (08 Beta) / L4D2 ─> Alien Swarm ─> F-Stop / Portal 2 ('09 Beta) ─> Portal 2 (retail base below)                                       
(HL2/Ep1/CS:S/DoD:S/TF2 Mac;                                  │ │                                                       ├─> Tactical Interv., INFRA
 GMod 11–12; Postal III)                                      │ │                                                       ├─> Respawn (Titanfall/Apex)
          │                                                   │ │                                                       ├─> Stanley Parable, Dear Esther
          v                                                   │ └──> Left 4 Dead: Survivors                             ├─> CS:GO (11 Beta -> Retail) (TF2 takes major parts of CS:GO (its prob P2 stuff) but not all of it)
Source 2013 / SDK 2013 + 2025 TF2 ┌───────────┐               │                                                         │     ├─> Insurgency (2014)
    ┌─────┴────┐    ┌─────────────┘           │               │                                                         │     ├─> Strata Source (P2:CE)
    │          ├─> TF2, CS:S, DoD:S, HL2:DM   └─────┐         └──────┬──────────────────────────────────────────────────┘     │
    │          │& GMod 13 (64bit / P2+TF2 backports)│                v                                       ┌────────────────┘
    │          ├─> Black Mesa & CSO2          ┌─────┘      Dota 2 (S1,2011) <────────────────────────────────┤
    │          ├─> Contagion (2014)           │                      │                                       │
    │          └─> ZPS, NMRiH, FoF, ...       │                      v                                       │
    v                                         │            Source 2 (2014) (L4D2S2 as Test Bed)              │
NVIDIA Shield (2014)      ┌───────────────────┘                      │                                       │
(Lightspeed / Tegra)      │                                          v                                       │
    ├────────────────────┐│                               Dota 2 Reborn (2015)                               │
    v                    ││                                          │                                       │
nillerusr Android        ││                          The Lab ─> SteamVR Home                                 │
(srceng2017 leak -> ADRD)││                                          │                                       │
    ┌────────────────────┘│                           Artifact ─> Underlords                                 │                                                                                                          
    v                     │                                     HL:A ├─ s&box                                │                                                                                                           
NinSwitch Portal: CC      │                                 Aperture Desk Job                                │
                          │                                          │                                       │
                          │                                         CS2 <────────────────────────────────────┤
                          │                                          │                                       │
                          │                                      Deadlock                                    │
                          └──────────────────────────────────────────────────────────────────────────────────┘
```

## Legend & Notes

### Symbols
* `─>`, `├─>`, `└─>` — Direct engine fork, port, or successor branch
* `v` / `^` — Vertical progression or backported engine features (some doesnt have v, > or < so think that they do, majorly seen in the Source 2 section, missing 5 v's and 1 >, CS:GO to TF2 section, missing 1 v)
* `<─` — Cross-branch asset, code, or engine migration (e.g., Portal 2 / CS:GO → Source 2)
* `┬` - Step(s) up your game type of progression 

### Key Branch Notes
* **GoldSrc (1998):** Heavily modified *Quake* / *Quake II* hybrid engine; spawned third-party forks (*Svengine*, *007: Nightfire*) and open-source reimplementations (*Xash3D / FWGS*).
* **Source 2004–2009 (Mainline):** Valve's primary single-player and multiplayer branch (*HL2* → *Orange Box* → *Source MP*), culminating in **SDK 2013** and the **2025 64-bit TF2 / Source MP** updates.
* **L4D → Portal 2 → CS:GO Branch:** Diverged after *Orange Box* to add multi-threaded rendering, VScript, and new UI systems (*Scaleform* → *Panorama*), later feeding code and tools into **Source 2**.
* **Mobile / Console ARM Ports (NVIDIA Shield):** Branched from *Source 2013* via NVIDIA's 2014 *Lightspeed / Tegra* Shield port, later reverse-engineered into the community Android port (*nillerusr / ADRD*) and official Nintendo Switch *Portal: Companion Collection*.
* **Source 2 (2014–Present):** Prototyped on *Left 4 Dead 2* test beds before debuting publicly with *Dota 2 Reborn* (2015), powering *Half-Life: Alyx*, *CS2*, *Deadlock*, and Facepunch's *s&box*.

