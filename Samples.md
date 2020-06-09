## Goal

- miniAOD samples of signal and background (without AK15 at this point) using the SVJProduction repository
- NTuples of signal and background (taking the above miniAODs as input) using the TreeMaker repository


## Signal

### GEN samples with HT>400, ~100k events, different masses, rinv = 0.0 or 0.3

Prefix: `root://cmseos.fnal.gov//store/user/lpcsusyhad/SVJ2017/boosted/gensamples/`

- **Mar25s-channel_mMed-150_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  ( 489 files, ~123424  evts total,    252 +/- 18   evts/file)
- **Mar25s-channel_mMed-150_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  ( 192 files, ~93555   evts total,    487 +/- 19   evts/file)
- **Mar25s-channel_mMed-250_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  ( 116 files, ~96906   evts total,    835 +/- 27   evts/file)
- **Mar25s-channel_mMed-250_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  (  58 files, ~94552   evts total,   1630 +/- 31   evts/file)
- **Mar25s-channel_mMed-450_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  (   9 files, ~98136   evts total,  10904 +/- 84   evts/file)
- **Mar25s-channel_mMed-450_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  (   4 files, ~87073   evts total,  21768 +/- 45   evts/file)
- **Mar25s-channel_mMed-50_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  ( 543 files, ~18390   evts total,     34 +/- 6    evts/file)
- **Mar25s-channel_mMed-50_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  ( 542 files, ~33134   evts total,     61 +/- 8    evts/file)
- **Mar25s-channel_mMed-650_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  (   5 files, ~96673   evts total,  19335 +/- 133  evts/file)
- **Mar25s-channel_mMed-650_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8**  
  (   2 files, ~77213   evts total,  38606 +/- 134  evts/file)


### Flat ntuples of the GEN level files above

These are single-file flat ntuples of the dataset above, analyzed with [the softdrop analyzer](https://github.com/boostedsvj/SVJAnalyzers-SoftdropAnalyzer/blob/master/python/AnalyzeSoftdrop.py).

These files contain also the dark quarks, dark hadrons, and final Z' decay products, so they can be used to make substructure plots.

prefix: `root://cmseos.fnal.gov//store/user/klijnsma/semivis/flatntuple_Apr30`

- **merged_Mar25s-channel_mMed-150_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (27495 evts)
- **merged_Mar25s-channel_mMed-250_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (96612 evts)
- **merged_Mar25s-channel_mMed-250_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (95442 evts)
- **merged_Mar25s-channel_mMed-450_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (98136 evts)
- **merged_Mar25s-channel_mMed-450_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (87073 evts)
- **merged_Mar25s-channel_mMed-50_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (19309 evts)
- **merged_Mar25s-channel_mMed-50_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (33386 evts)
- **merged_Mar25s-channel_mMed-650_mDark-20_rinv-0.3_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (96673 evts)
- **merged_Mar25s-channel_mMed-650_mDark-20_rinv-0_alpha-peak_HT400_13TeV-madgraphMLM-pythia8.root**  
  (77213 evts)

### MINIAOD samples with mMed = 300, mDark = 10, ~1M events, rinv scan

Prefix: `root://cmseos.fnal.gov//store/user/lpcsusyhad/chpapage/mZprime300_mDark10/`

- **rinv0p01/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.01_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p1/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.1_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p2/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.2_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p3/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.3_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p4/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.4_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p5/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.5_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p6/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.6_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p7/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.7_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p8/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.8_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)
- **rinv0p9/MINIAOD/step4_MINIAOD_s-channel_mMed-300_mDark-10_rinv-0.9_alpha-0.2_13TeV-madgraphMLM-pythia8_n-1000_part-*.root**  
  ( 1000 files, 824289 evts total,    ~824  evts/file)

## Background

### Flat ntuples of miniAOD with TreeMaker, including AK15 jets

These samples contain ntuples of only the first 50 files of each background. Some backgrounds failed (even after resubmission), but the main ones made it through. Total disk usage for this is 386.12 GB.

prefix: `root://cmseos.fnal.gov//store/user/klijnsma/semivis/treemaker_bkg_May18`

- **Autumn18.TTJets_SingleLeptFromTbar_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~1841383 evts total, 36828 +/- 12094 evts/file)
- **Autumn18.TTJets_SingleLeptFromT_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~1583880 evts total, 31678 +/- 15419 evts/file)
- **Autumn18.TTJets_DiLept_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~1236140 evts total, 24723 +/- 14379 evts/file)
- **Autumn18.TTJets_HT-600to800_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~1030533 evts total, 20611 +/- 14400 evts/file)
- **Autumn18.TTJets_HT-800to1200_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~642690 evts total, 12854 +/- 12524 evts/file)
- **Autumn18.TTJets_HT-1200to2500_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~1396047 evts total, 27921 +/- 15665 evts/file)
- **Autumn18.TTJets_HT-2500toInf_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~1558850 evts total, 31177 +/- 13618 evts/file)
- **Autumn18.QCD_Pt_80to120_TuneCP5_13TeV_pythia8**  
  (50 files, ~3566667 evts total, 71333 +/- 10562 evts/file)
- **Autumn18.QCD_Pt_120to170_TuneCP5_13TeV_pythia8**  
  (50 files, ~3850000 evts total, 77000 +/- 6272 evts/file)
- **Autumn18.QCD_Pt_170to300_TuneCP5_13TeV_pythia8**  
  (50 files, ~3033333 evts total, 60667 +/- 17211 evts/file)
- **Autumn18.QCD_Pt_300to470_TuneCP5_13TeV_pythia8**  
  (50 files, ~3626667 evts total, 72533 +/- 12209 evts/file)
- **Autumn18.QCD_Pt_470to600_TuneCP5_13TeV_pythia8**  
  (50 files, ~3600000 evts total, 72000 +/- 10532 evts/file)
- **Autumn18.QCD_Pt_600to800_TuneCP5_13TeV_pythia8**  
  (50 files, ~1790000 evts total, 35800 +/- 11513 evts/file)
- **Autumn18.QCD_Pt_800to1000_TuneCP5_13TeV_pythia8_ext1**  
  (50 files, ~1750000 evts total, 35000 +/- 17274 evts/file)
- **Autumn18.QCD_Pt_1000to1400_TuneCP5_13TeV_pythia8**  
  (50 files, ~1850000 evts total, 37000 +/- 12759 evts/file)
- **Autumn18.QCD_Pt_1400to1800_TuneCP5_13TeV_pythia8**  
  (50 files, ~1940000 evts total, 38800 +/- 11143 evts/file)
- **Autumn18.QCD_Pt_1800to2400_TuneCP5_13TeV_pythia8**  
  (34 files, ~1507107 evts total, 44327 +/- 5837 evts/file)
- **Autumn18.QCD_Pt_2400to3200_TuneCP5_13TeV_pythia8**  
  (39 files, ~1419600 evts total, 36400 +/- 10788 evts/file)
- **Autumn18.QCD_Pt_3200toInf_TuneCP5_13TeV_pythia8**  
  (29 files, ~883533 evts total, 30467 +/- 12873 evts/file)
- **Autumn18.WJetsToLNu_HT-70To100_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~3467450 evts total, 69349 +/- 20993 evts/file)
- **Autumn18.WJetsToLNu_HT-100To200_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~2655517 evts total, 53110 +/- 19335 evts/file)
- **Autumn18.WJetsToLNu_HT-200To400_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~2678483 evts total, 53570 +/- 22681 evts/file)
- **Autumn18.WJetsToLNu_HT-400To600_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~1285380 evts total, 25708 +/- 17053 evts/file)
- **Autumn18.WJetsToLNu_HT-600To800_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (49 files, ~1056891 evts total, 21569 +/- 16098 evts/file)
- **Autumn18.WJetsToLNu_HT-800To1200_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~885563 evts total, 17711 +/- 14432 evts/file)
- **Autumn18.WJetsToLNu_HT-1200To2500_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~870763 evts total, 17415 +/- 14722 evts/file)
- **Autumn18.WJetsToLNu_HT-2500ToInf_TuneCP5_13TeV-madgraphMLM-pythia8**  
  (50 files, ~945510 evts total, 18910 +/- 12168 evts/file)
- **Autumn18.ZJetsToNuNu_HT-100To200_13TeV-madgraph**  
  (31 files, ~2061027 evts total, 66485 +/- 22479 evts/file)
- **Autumn18.ZJetsToNuNu_HT-200To400_13TeV-madgraph**  
  (50 files, ~3053903 evts total, 61078 +/- 14184 evts/file)
- **Autumn18.ZJetsToNuNu_HT-400To600_13TeV-madgraph**  
  (0 files, ~nan evts total, nan +/- nan evts/file)
- **Autumn18.ZJetsToNuNu_HT-600To800_13TeV-madgraph**  
  (44 files, ~893397 evts total, 20304 +/- 14529 evts/file)
- **Autumn18.ZJetsToNuNu_HT-800To1200_13TeV-madgraph**  
  (50 files, ~1060000 evts total, 21200 +/- 16178 evts/file)
- **Autumn18.ZJetsToNuNu_HT-1200To2500_13TeV-madgraph**  
  (26 files, ~389411 evts total, 14977 +/- 14420 evts/file)
- **Autumn18.ZJetsToNuNu_HT-2500ToInf_13TeV-madgraph**  
  (50 files, ~282167 evts total, 5643 +/- 5086 evts/file)