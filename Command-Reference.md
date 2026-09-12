# Command reference

Generated from `thugsrf 0.3.0 --help`. Global `--frequency` accepts Hz/kHz/MHz/GHz; other numeric options retain the units shown in their help.

## thugsrf

```text
THUGS(red) RF — radio signal intelligence workbench

Usage: thugsrf [OPTIONS] [COMMAND]

Commands:
  tui          Open the responsive terminal workbench. Live reception starts with Space
  listen       Listen to AM, narrow FM or broadcast FM through ALSA
  talk         Send microphone audio with HackRF; explicit finite transmission
  export-pcap  Decode RF/audio into real protocol packets for Wireshark
  sigid        Sync or search SigID Wiki factual signal metadata in local SQLite
  frequency    Import and search local frequency reference lists
  channels     Manage your local channel/repeater directory
  doctor       Inspect connected SDR and ALSA devices
  config       Print or edit user settings
  record       Capture RF IQ or audio WAV, plus metadata, without overwriting a file
  analyze      Analyze recorded IQ/WAV; saves an investigation to SQLite
  scan         Scan a finite frequency range with passive captures
  decode       Decode FM RDS, envelope pulses, or FSK discriminator values
  encode       Encode binary symbols as OOK IQ or Bell 202 AFSK audio. Does not transmit
  demod        Demodulate centered AM/FM IQ into mono WAV
  replay       Transmit a finite signed 8-bit IQ file with HackRF
  play         Play WAV through an ALSA audio output
  addon        Inspect, enable, or run user-installed addons
  ai           Ask an LLM about measured IQ/WAV features or a spectrum image
  identify     Run all enabled signal identifiers against a recording or packet capture
  history      Show investigation history, or export a stored JSON report
  help         Print this message or the help of the given subcommand(s)

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
  -V, --version                    Print version

Run without a command for the TUI. Frequencies accept Hz, kHz, MHz or GHz; sample rates are in Hz.
```

## thugsrf tui

```text
Open the responsive terminal workbench. Live reception starts with Space

Usage: thugsrf tui [OPTIONS]

Options:
      --demo                       
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf listen

```text
Listen to AM, narrow FM or broadcast FM through ALSA

Usage: thugsrf listen [OPTIONS]

Options:
      --device <DEVICE>            
      --mode <MODE>                [default: fm]
      --bandwidth <BANDWIDTH>      
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
      --seconds <SECONDS>          [default: 3600]
  -h, --help                       Print help
```

## thugsrf talk

```text
Send microphone audio with HackRF; explicit finite transmission

Usage: thugsrf talk [OPTIONS]

Options:
      --confirm-tx                 
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --mode <MODE>                [default: fm]
      --sample-rate <SAMPLE_RATE>  
      --seconds <SECONDS>          [default: 10]
      --ctcss <CTCSS>              [default: 0]
  -h, --help                       Print help
```

## thugsrf export-pcap

```text
Decode RF/audio into real protocol packets for Wireshark

Usage: thugsrf export-pcap [OPTIONS] --protocol <PROTOCOL> <INPUT> <OUTPUT>

Arguments:
  <INPUT>   
  <OUTPUT>  

Options:
      --device <DEVICE>            
      --protocol <PROTOCOL>        
      --format <FORMAT>            [default: auto]
      --frequency <FREQUENCY>      
      --options <OPTIONS>          [default: {}]
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf sigid

```text
Sync or search SigID Wiki factual signal metadata in local SQLite

Usage: thugsrf sigid [OPTIONS] <COMMAND>

Commands:
  sync    
  status  
  lookup  
  help    Print this message or the help of the given subcommand(s)

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf sigid sync

```text
Usage: thugsrf sigid sync [OPTIONS]

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf sigid status

```text
Usage: thugsrf sigid status [OPTIONS]

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf sigid lookup

```text
Usage: thugsrf sigid lookup [OPTIONS]

Options:
      --bandwidth <BANDWIDTH>      
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --modulation <MODULATION>    
      --mode <MODE>                
      --sample-rate <SAMPLE_RATE>  
      --limit <LIMIT>              [default: 15]
  -h, --help                       Print help
```

## thugsrf frequency

```text
Import and search local frequency reference lists

Usage: thugsrf frequency [OPTIONS] <COMMAND>

Commands:
  sources  
  import   
  lookup   
  help     Print this message or the help of the given subcommand(s)

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf frequency sources

```text
Usage: thugsrf frequency sources [OPTIONS]

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf frequency import

```text
Usage: thugsrf frequency import [OPTIONS] <INPUT>

Arguments:
  <INPUT>  

Options:
      --device <DEVICE>            
      --source <SOURCE>            [default: http://www.dkscan.dk/frekvens.htm]
      --frequency <FREQUENCY>      
      --region <REGION>            [default: DK]
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf frequency lookup

```text
Usage: thugsrf frequency lookup [OPTIONS]

Options:
      --device <DEVICE>            
      --tolerance <TOLERANCE>      [default: 12500]
      --frequency <FREQUENCY>      
      --region <REGION>            [default: DK]
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf channels

```text
Manage your local channel/repeater directory

Usage: thugsrf channels [OPTIONS] [COMMAND]

Commands:
  set     
  add     
  remove  
  help    Print this message or the help of the given subcommand(s)

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf channels set

```text
Usage: thugsrf channels set [OPTIONS] <INDEX> <FIELD> <VALUE>

Arguments:
  <INDEX>  
  <FIELD>  
  <VALUE>  

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf channels add

```text
Usage: thugsrf channels add [OPTIONS] --rx <RX> <NAME>

Arguments:
  <NAME>  

Options:
      --device <DEVICE>            
      --rx <RX>                    
      --frequency <FREQUENCY>      
      --tx <TX>                    
      --ctcss <CTCSS>              [default: 0]
      --sample-rate <SAMPLE_RATE>  
      --mode <MODE>                [default: fm]
      --bandwidth <BANDWIDTH>      [default: 12500]
      --source <SOURCE>            [default: "User supplied"]
  -h, --help                       Print help
```

## thugsrf channels remove

```text
Usage: thugsrf channels remove [OPTIONS] <INDEX>

Arguments:
  <INDEX>  

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf doctor

```text
Inspect connected SDR and ALSA devices

Usage: thugsrf doctor [OPTIONS]

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf config

```text
Print or edit user settings

Usage: thugsrf config [OPTIONS] [COMMAND]

Commands:
  set   
  path  
  help  Print this message or the help of the given subcommand(s)

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf config set

```text
Usage: thugsrf config set [OPTIONS] <KEY> <VALUE>

Arguments:
  <KEY>    
  <VALUE>  

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf config path

```text
Usage: thugsrf config path [OPTIONS]

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf record

```text
Capture RF IQ or audio WAV, plus metadata, without overwriting a file

Usage: thugsrf record [OPTIONS] <OUTPUT>

Arguments:
  <OUTPUT>  

Options:
      --device <DEVICE>            
      --seconds <SECONDS>          [default: 5]
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf analyze

```text
Analyze recorded IQ/WAV; saves an investigation to SQLite

Usage: thugsrf analyze [OPTIONS] <INPUT>

Arguments:
  <INPUT>  

Options:
      --device <DEVICE>            
      --format <FORMAT>            [default: cs8]
      --frequency <FREQUENCY>      
      --png <PNG>                  
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf scan

```text
Scan a finite frequency range with passive captures

Usage: thugsrf scan [OPTIONS] --start <START> --end <END> --step <STEP>

Options:
      --device <DEVICE>            
      --start <START>              
      --end <END>                  
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
      --step <STEP>                
      --seconds <SECONDS>          [default: 1]
  -h, --help                       Print help
```

## thugsrf decode

```text
Decode FM RDS, envelope pulses, or FSK discriminator values

Usage: thugsrf decode [OPTIONS] <INPUT>

Arguments:
  <INPUT>  

Options:
      --device <DEVICE>            
      --mode <MODE>                [default: ook]
      --format <FORMAT>            [default: cs8]
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf encode

```text
Encode binary symbols as OOK IQ or Bell 202 AFSK audio. Does not transmit

Usage: thugsrf encode [OPTIONS] --bits <BITS> <OUTPUT>

Arguments:
  <OUTPUT>  

Options:
      --bits <BITS>                
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --mode <MODE>                [default: ook]
      --baud <BAUD>                [default: 1200]
      --sample-rate <SAMPLE_RATE>  
      --rate <RATE>                [default: 48000]
  -h, --help                       Print help
```

## thugsrf demod

```text
Demodulate centered AM/FM IQ into mono WAV

Usage: thugsrf demod [OPTIONS] <INPUT> <OUTPUT>

Arguments:
  <INPUT>   
  <OUTPUT>  

Options:
      --device <DEVICE>            
      --mode <MODE>                [default: fm]
      --format <FORMAT>            [default: cs8]
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf replay

```text
Transmit a finite signed 8-bit IQ file with HackRF

Usage: thugsrf replay [OPTIONS] <INPUT>

Arguments:
  <INPUT>  

Options:
      --confirm-tx                 
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --gain <GAIN>                [default: 0]
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf play

```text
Play WAV through an ALSA audio output

Usage: thugsrf play [OPTIONS] <INPUT>

Arguments:
  <INPUT>  

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf addon

```text
Inspect, enable, or run user-installed addons

Usage: thugsrf addon [OPTIONS] <COMMAND>

Commands:
  install      Install bundled modules without overwriting user files
  list         
  toggle       
  enable       
  disable      
  run          
  run-enabled  
  help         Print this message or the help of the given subcommand(s)

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf addon install

```text
Install bundled modules without overwriting user files

Usage: thugsrf addon install [OPTIONS]

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf addon list

```text
Usage: thugsrf addon list [OPTIONS]

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf addon toggle

```text
Usage: thugsrf addon toggle [OPTIONS] <NAME>

Arguments:
  <NAME>  

Options:
      --device <DEVICE>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf addon enable

```text
Usage: thugsrf addon enable [OPTIONS] <NAME>

Arguments:
  <NAME>  

Options:
      --device <DEVICE>            
      --kind <KIND>                
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf addon disable

```text
Usage: thugsrf addon disable [OPTIONS] <NAME>

Arguments:
  <NAME>  

Options:
      --device <DEVICE>            
      --kind <KIND>                
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf addon run

```text
Usage: thugsrf addon run [OPTIONS] <NAME> <INPUT>

Arguments:
  <NAME>   
  <INPUT>  

Options:
      --device <DEVICE>            
      --format <FORMAT>            [default: auto]
      --frequency <FREQUENCY>      
      --options <OPTIONS>          [default: {}]
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf addon run-enabled

```text
Usage: thugsrf addon run-enabled [OPTIONS] <INPUT>

Arguments:
  <INPUT>  

Options:
      --device <DEVICE>            
      --kind <KIND>                [default: decoders]
      --format <FORMAT>            [default: auto]
      --frequency <FREQUENCY>      
      --options <OPTIONS>          [default: {}]
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf ai

```text
Ask an LLM about measured IQ/WAV features or a spectrum image

Usage: thugsrf ai [OPTIONS]

Options:
      --device <DEVICE>            
      --input <INPUT>              
      --frequency <FREQUENCY>      
      --image <IMAGE>              
      --format <FORMAT>            [default: cs8]
      --sample-rate <SAMPLE_RATE>  
      --question <QUESTION>        [default: "Identify plausible signals and useful next measurements."]
  -h, --help                       Print help
```

## thugsrf identify

```text
Run all enabled signal identifiers against a recording or packet capture

Usage: thugsrf identify [OPTIONS] <INPUT>

Arguments:
  <INPUT>  

Options:
      --device <DEVICE>            
      --format <FORMAT>            [default: auto]
      --frequency <FREQUENCY>      
      --options <OPTIONS>          [default: {}]
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```

## thugsrf history

```text
Show investigation history, or export a stored JSON report

Usage: thugsrf history [OPTIONS]

Options:
      --device <DEVICE>            
      --export <EXPORT>            
      --frequency <FREQUENCY>      
      --sample-rate <SAMPLE_RATE>  
  -h, --help                       Print help
```
