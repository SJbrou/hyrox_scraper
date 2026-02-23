# hyrox_scraper

Scraper for the hyrox race results from season 1-8.

Results are scraped from [https://hyrox.r.mikatiming.com/](https://hyrox.r.mikatiming.com/). Under the hood, the results website from hyrox seems to request data from this mikatiming website. 

Individual athlete pages show the following information:

| f-time Class | Label | Split Type |
| :--- | :--- | :--- |
| `f-time_84` | Rox In | Roxzone Entry |
| `f-time_85` | 1000m SkiErg In | Station Entry |
| `f-time_51` | 1000m SkiErg Out | Station Exit |
| `f-time_86` | Rox Out | Roxzone Exit |
| `f-time_87` | Rox In | Roxzone Entry |
| `f-time_88` | 50m Sled Push In | Station Entry |
| `f-time_52` | 50m Sled Push Out | Station Exit |
| `f-time_89` | Rox Out | Roxzone Exit |
| `f-time_90` | Rox In | Roxzone Entry |
| `f-time_91` | 50m Sled Pull In | Station Entry |
| `f-time_53` | 50m Sled Pull Out | Station Exit |
| `f-time_92` | Rox Out | Roxzone Exit |
| `f-time_93` | Rox In | Roxzone Entry |
| `f-time_94` | 80m Burpee Broad Jump In | Station Entry |
| `f-time_54` | 80m Burpee Broad Jump Out | Station Exit |
| `f-time_95` | Rox Out | Roxzone Exit |
| `f-time_96` | Rox In | Roxzone Entry |
| `f-time_97` | 1000m Row In | Station Entry |
| `f-time_55` | 1000m Row Out | Station Exit |
| `f-time_98` | Rox Out | Roxzone Exit |
| `f-time_99` | Rox In | Roxzone Entry |
| `f-time_100` | 200m Farmers Carry In | Station Entry |
| `f-time_56` | 200m Farmers Carry Out | Station Exit |
| `f-time_101` | Rox Out | Roxzone Exit |
| `f-time_102` | Rox In | Roxzone Entry |
| `f-time_103` | 100m Sandbag Lunges In | Station Entry |
| `f-time_57` | 100m Sandbag Lunges Out | Station Exit |
| `f-time_104` | Rox Out | Roxzone Exit |
| `f-time_105` | Wall Balls In | Final Station Entry |
| `f-time_finish_netto` | Total | Finish Line |

This leads me to believe that there are more recorded timestamps. This seems logical, as each 1000m run consists of multiple laps, and thus the athlete crosses the same timing map multiple times per run. 
I would be intrested in analysing these 'intermediate' timestamps as well, but have not found a way to retrieve them yet. If you know how to do this, please let me know!

## Data structure


| f-time Class | Label | Split Type |
| :--- | :--- | :--- |
| `f-time_84` | Rox In | Roxzone Entry |
| `f-time_85` | 1000m SkiErg In | Station Entry |
| `f-time_51` | 1000m SkiErg Out | Station Exit |
| `f-time_86` | Rox Out | Roxzone Exit |
| `f-time_87` | Rox In | Roxzone Entry |
| `f-time_88` | 50m Sled Push In | Station Entry |
| `f-time_52` | 50m Sled Push Out | Station Exit |
| `f-time_89` | Rox Out | Roxzone Exit |
| `f-time_90` | Rox In | Roxzone Entry |
| `f-time_91` | 50m Sled Pull In | Station Entry |
| `f-time_53` | 50m Sled Pull Out | Station Exit |
| `f-time_92` | Rox Out | Roxzone Exit |
| `f-time_93` | Rox In | Roxzone Entry |
| `f-time_94` | 80m Burpee Broad Jump In | Station Entry |
| `f-time_54` | 80m Burpee Broad Jump Out | Station Exit |
| `f-time_95` | Rox Out | Roxzone Exit |
| `f-time_96` | Rox In | Roxzone Entry |
| `f-time_97` | 1000m Row In | Station Entry |
| `f-time_55` | 1000m Row Out | Station Exit |
| `f-time_98` | Rox Out | Roxzone Exit |
| `f-time_99` | Rox In | Roxzone Entry |
| `f-time_100` | 200m Farmers Carry In | Station Entry |
| `f-time_56` | 200m Farmers Carry Out | Station Exit |
| `f-time_101` | Rox Out | Roxzone Exit |
| `f-time_102` | Rox In | Roxzone Entry |
| `f-time_103` | 100m Sandbag Lunges In | Station Entry |
| `f-time_57` | 100m Sandbag Lunges Out | Station Exit |
| `f-time_104` | Rox Out | Roxzone Exit |
| `f-time_105` | Wall Balls In | Final Station Entry |
| `f-time_finish_netto` | Total | Finish Line |