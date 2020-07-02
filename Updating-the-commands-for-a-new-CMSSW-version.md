Each different CMSSW version, era, or conditions setting can introduce changes to the cmsDriver.py command configuration.
One of the safest way of creating full simulation workflows that are up-to-date is using the runTheMatrix.py command.

To see all the available geometries: https://github.com/cms-sw/cmssw/tree/master/Configuration/Geometry
We usually want the latest available CMSSW version and the latest Calorimeter (HGCal) geometry. As of now, this is CMSSW_11_2_0_pre1 and C11. The geometry that has a C11 calorimeter is D57. 
List all the workflows that match our requirements
```bash
runTheMatrix.py -w upgrade -n | grep SingleGammaPt | grep 2026D57_
```
This yields the following
```
27004.0 SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57 
27005.0 SingleGammaPt35_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57 
27090.0 SingleGammaPt25Eta1p7_2p7_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57 
```
We can select the first one, 27004.0. Then, generate the workflow
```bash
runTheMatrix.py -w upgrade -l 27004.0 --command="--no_exec"
```
which generates
```
ignoring non-requested file relval_standard
ignoring non-requested file relval_highstats
ignoring non-requested file relval_pileup
ignoring non-requested file relval_generator
ignoring non-requested file relval_extendedgen
ignoring non-requested file relval_production
ignoring non-requested file relval_ged
processing relval_upgrade
ignoring non-requested file relval_2017
ignoring non-requested file relval_2026
ignoring non-requested file relval_identity
ignoring non-requested file relval_machine
ignoring non-requested file relval_premix
Running in 4 thread(s)

Preparing to run 27004.0 SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57

# in: /uscms_data/d3/chpapage/CMSSW_11_2_0_pre1/src going to execute cd 27004.0_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57
 cmsDriver.py SingleGammaPt10_pythia8_cfi  --conditions auto:phase2_realistic_T15 -n 10 --era Phase2C9 --eventcontent FEVTDEBUG --relval 9000,100 -s GEN,SIM --datatier GEN-SIM --beamspot HLLHC --geometry Extended2026D57 --no_exec --fileout file:step1.root  > step1_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57.log  2>&1
 

# in: /uscms_data/d3/chpapage/CMSSW_11_2_0_pre1/src going to execute cd 27004.0_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57
 cmsDriver.py step2  --conditions auto:phase2_realistic_T15 -s DIGI:pdigi_valid,L1,L1TrackTrigger,DIGI2RAW,HLT:@fake2 --datatier GEN-SIM-DIGI-RAW -n 10 --geometry Extended2026D57 --era Phase2C9 --eventcontent FEVTDEBUGHLT --no_exec --filein  file:step1.root  --fileout file:step2.root  > step2_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57.log  2>&1
 

# in: /uscms_data/d3/chpapage/CMSSW_11_2_0_pre1/src going to execute cd 27004.0_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57
 cmsDriver.py step3  --conditions auto:phase2_realistic_T15 -s RAW2DIGI,L1Reco,RECO,RECOSIM,PAT,VALIDATION:@phase2Validation+@miniAODValidation,DQM:@phase2+@miniAODDQM --datatier GEN-SIM-RECO,MINIAODSIM,DQMIO -n 10 --geometry Extended2026D57 --era Phase2C9 --eventcontent FEVTDEBUGHLT,MINIAODSIM,DQM --no_exec --filein  file:step2.root  
 --fileout file:step3.root  > step3_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57.log  2>&1

# in: /uscms_data/d3/chpapage/CMSSW_11_2_0_pre1/src going to execute cd 27004.0_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57
 cmsDriver.py step4  --conditions auto:phase2_realistic_T15 -s HARVESTING:@phase2Validation+@phase2+@miniAODValidation+@miniAODDQM --scenario pp --filetype DQM --geometry Extended2026D57 --era Phase2C9 --mc  --no_exec -n 100  --filein file:step3_inDQM.root --fileout file:step4.root  > step4_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57.log  2>&1
 
27004.0_SingleGammaPt10+SingleGammaPt10_pythia8_2026D57_GenSimHLBeamSpotFull+DigiFullTrigger_2026D57+RecoFullGlobal_2026D57+HARVESTFullGlobal_2026D57 Step0-PASSED Step1-PASSED Step2-PASSED Step3-PASSED  - time date Thu Jul  2 18:13:00 2020-date Thu Jul  2 18:10:16 2020; exit: 0 0 0 0
1 1 1 1 tests passed, 0 0 0 0 failed

```
from which we want to keep
```bash
cmsDriver.py SingleGammaPt10_pythia8_cfi --conditions auto:phase2_realistic_T15 -n 10 --era Phase2C9 --eventcontent FEVTDEBUG --relval 9000,100 -s GEN,SIM --datatier GEN-SIM --beamspot HLLHC --geometry Extended2026D57 --fileout file:step1.root

cmsDriver.py step2 --conditions auto:phase2_realistic_T15 -s DIGI:pdigi_valid,L1,L1TrackTrigger,DIGI2RAW,HLT:@fake2 --datatier GEN-SIM-DIGI-RAW -n 10 --geometry Extended2026D57 --era Phase2C9 --eventcontent FEVTDEBUGHLT --filein  file:step1.root  --fileout file:step2.root

cmsDriver.py step3 --conditions auto:phase2_realistic_T15 -s RAW2DIGI,L1Reco,RECO,RECOSIM,PAT,VALIDATION:@phase2Validation+@miniAODValidation,DQM:@phase2+@miniAODDQM --datatier GEN-SIM-RECO,MINIAODSIM,DQMIO -n 10 --geometry Extended2026D57 --era Phase2C9 --eventcontent FEVTDEBUGHLT,MINIAODSIM,DQM --filein file:step2.root --fileout file:step3.root
```
Notice that ```--no_exec``` is not kept. 

These 4 commands should be cross checked with the commands that are hard-coded in the ```step#.py``` scripts. Usually the only options that might need editing are the conditions and era. 