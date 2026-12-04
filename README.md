# SPASE
SPASE metadata resource descriptions with ESA naming authority




## SPASE
The Space Physics Archive Search and Extract (SPASE) consortium is an international community establishing standards and services to enable the open exchange of Heliophysics data (https://spase-group.org/index.html). SPASE administers the metadata registry available on the Heliophysics Data Environment (HPDE) GitHub (https://github.com/hpde) of all agencies Heliophysics missions.

## HPA SPASE repository
This repository contains datasets and missions metadata descriptions from ESA led missions.

## Link to HPDE GitHub
SPASE descriptions of ESA led missions will be mirrored at the HPDE GitHub. The mirroring process is coordinated between ESA and the SPASE Metadata Working Group (SMWG) and will occur on a regular basis.

## How to suggest changes
Changes to our SPASE descriptions are possible and can be requested via email: ESDC-HPA@cosmos.esa.int. To request a change please use [ChangeRequest SPASE] tag + file name in the email title.

## Privacy Notice
Read [SCI_Heliophysics-Archive-(HPA)_privacy-notice_DPNR-2851_28042025.pdf](https://github.com/HPA-ESDC-ESA-INT/SPASE/blob/main/SCI_Heliophysics-Archive-(HPA)_privacy-notice_DPNR-2851_28042025.pdf) to learn how personal data from SPASE descriptions is processed by ESA.

## Currently available in the ESA SPASE Repository:

```bash
SPASE
   |___ESA
   |    |___PERSON
   |    |___Repository
   |          |___ESDC   
   |
   |___ESA-NASA
   |     |___Instrument
   |     |    |___SolarOrbiter
   |     |    |     |___MAG
   |     |    |     |___SWA   
   |     |    |
   |     |    |___Cluster
   |     |          |___ASPOC
   |     |          |___CIS
   |     |          |___DWP
   |     |          |___EDI
   |     |          |___EFW   
   |     |          |___FGM
   |     |          |___PEACE
   |     |          |___RAPID   
   |     |          |___STAFF
   |     |          |___WBD
   |     |          |___WHISPER
   |     |   
   |     |___Observatory
   |     |    |___SolarOrbiter
   |     |    |___Cluster   
   |     |   
   |     |   
   |     |___NumericalData
   |          |___SolarOrbiter
   |          |     |___MAG
   |          |     |    |___L2
   |          |     |        
   |          |     |___SWA   
   |          |     |    |___EAS
   |          |     |    |     |___L2
   |          |     |    |          |___PAD
   |          |     |    |___EAS1
   |          |     |    |     |___L2
   |          |     |    |          |___NM3D
   |          |     |    |   
   |          |     |    |___HIS
   |          |     |    |     |___L3
   |          |     |    |          |___Composition   
   |          |     |    |___PAS
   |          |     |          |___L2
   |          |     |               |___VDF
   |          |     |               |___Ground-Moments   
   |          |     |               |___EnergyFlux
   |          |
   |          |___Cluster
   |          |     |___C1
   |          |     |    |___CIS
   |          |     |    |     |___HIA
   |          |     |    |     |    |___Onboard-Moments
   |          |     |    |     |    |___PAD
   |          |     |    |     |        |___PF   
   |          |     |    |     |___CODIF
   |          |     |    |          |___1D
   |          |     |    |          |    |___PEF   
   |          |     |    |          |___HS
   |          |     |    |          |    |___H1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD
   |          |     |    |          |    |___He1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD   
   |          |     |    |          |    |___He2   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD
   |          |     |    |          |    |___O1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___PEF   
   |          |     |    |          |    |___PAD
   |          |     |    |          |         |___HS
   |          |     |    |          |___RPA
   |          |     |    |               |___H1
   |          |     |    |               |    |___PEF
   |          |     |    |               |___He1
   |          |     |    |               |    |___PEF
   |          |     |    |               |___He2
   |          |     |    |               |    |___PEF
   |          |     |    |               |___O1
   |          |     |    |               |    |___PEF    
   |          |     |    |
   |          |     |    |___DWP
   |          |     |    |     |___PCOR
   |          |     |    |          |___FX
   |          |     |    |          |___ST
   |          |     |    |   
   |          |     |    |___EDI
   |          |     |    |     |___MP
   |          |     |    |     |___SPIN
   |          |     |    |   
   |          |     |    |___EFW
   |          |     |    |     |___3D_Drift_Velocity
   |          |     |    |     |    |___GSE
   |          |     |    |     |    |___ISR2
   |          |     |    |     |___E_Field
   |          |     |    |     |    |___2D
   |          |     |    |     |    |    |___ISR2
   |          |     |    |     |    |___3D
   |          |     |    |     |    |    |___GSE
   |          |     |    |     |    |    |___ISR2
   |          |     |    |     |___Internal_Burst_Mode
   |          |     |    |     |    |___2D_Electric_Field
   |          |     |    |     |    |___3D_MagneticField
   |          |     |    |     |    |___Spacecraft_Potential
   |          |     |    |     |___SC_Potential
   |          |     |    |
   |          |     |    |___FGM
   |          |     |    |     |___SPIN
   |          |     |    |     |___5VPS
   |          |     |    |     |___FULL
   |          |     |    |   
   |          |     |    |___PEACE
   |          |     |    |     |___MOMENTS
   |          |     |    |     |___PITCH
   |          |     |    |          |___SPIN
   |          |     |    |               |___DEFlux
   |          |     |    |               |___DPFlux
   |          |     |    |               |___PSD
   |          |     |    |
   |          |     |    |___RAPID
   |          |     |    |     |___OmniDirectionalDistribution
   |          |     |    |          |___DifferentialFlux
   |          |     |    |          
   |          |     |    |___STAFF
   |          |     |    |     |___PSD
   |          |     |    |     |___PPP   
   |          |     |    |     |___CWF/GSE
   |          |     |    |     |___CS
   |          |     |    |          |___HBR
   |          |     |    |          |___NBR
   |          |     |    |   
   |          |     |    |___WBD
   |          |     |    |     |___BM2
   |          |     |    |
   |          |     |    |___WHISPER
   |          |     |          |___ELECTRON_DENSITY
   |          |     |          |___PSD
   |          |     |          |    |___ACTIVE
   |          |     |          |    |___NATURAL
   |          |     |          |    |___PASSIVE_ACTIVE
   |          |     |          |___WAVE_FORM_ENERGY
   |          |     |
   |          |     |___C2
   |          |     |    |___ASPOC
   |          |     |    |     |___IONC
   |          |     |    |     |___IONS
   |          |     |    |
   |          |     |    |___DWP
   |          |     |    |     |___PCOR
   |          |     |    |          |___FX
   |          |     |    |          |___ST
   |          |     |    |   
   |          |     |    |___EDI
   |          |     |    |     |___MP
   |          |     |    |     |___SPIN
   |          |     |    |   
   |          |     |    |___EFW
   |          |     |    |     |___3D_Drift_Velocity
   |          |     |    |     |    |___GSE
   |          |     |    |     |    |___ISR2
   |          |     |    |     |___E_Field
   |          |     |    |     |    |___2D
   |          |     |    |     |    |    |___ISR2
   |          |     |    |     |    |___3D
   |          |     |    |     |    |    |___GSE
   |          |     |    |     |    |    |___ISR2
   |          |     |    |     |___Internal_Burst_Mode
   |          |     |    |     |    |___2D_Electric_Field
   |          |     |    |     |    |___3D_MagneticField
   |          |     |    |     |    |___Spacecraft_Potential
   |          |     |    |     |___SC_Potential
   |          |     |    |
   |          |     |    |___FGM
   |          |     |    |     |___SPIN
   |          |     |    |     |___5VPS
   |          |     |    |     |___FULL
   |          |     |    |   
   |          |     |    |___PEACE
   |          |     |    |     |___MOMENTS
   |          |     |    |     |___PITCH
   |          |     |    |         |___SPIN
   |          |     |    |              |___DEFlux
   |          |     |    |              |___DPFlux
   |          |     |    |              |___PSD
   |          |     |    |
   |          |     |    |___RAPID
   |          |     |    |     |___OmniDirectionalDistribution
   |          |     |    |          |___DifferentialFlux
   |          |     |    |   
   |          |     |    |___STAFF
   |          |     |    |     |___PSD
   |          |     |    |     |___PPP   
   |          |     |    |     |___CWF/GSE
   |          |     |    |     |___CS
   |          |     |    |          |___HBR
   |          |     |    |          |___NBR
   |          |     |    |    
   |          |     |    |___WBD
   |          |     |    |     |___BM2   
   |          |     |    |
   |          |     |    |___WHISPER
   |          |     |          |___ELECTRON_DENSITY
   |          |     |          |___PSD
   |          |     |          |    |___ACTIVE
   |          |     |          |    |___NATURAL
   |          |     |          |    |___PASSIVE_ACTIVE
   |          |     |          |___WAVE_FORM_ENERGY
   |          |     |
   |          |     |___C3
   |          |     |    |___ASPOC
   |          |     |    |     |___IONC
   |          |     |    |     |___IONS
   |          |     |    |   
   |          |     |    |___CIS
   |          |     |    |     |___HIA
   |          |     |    |     |    |___Onboard-Moments
   |          |     |    |     |    |___PAD
   |          |     |    |     |         |___PF   
   |          |     |    |     |___CODIF
   |          |     |    |          |___1D
   |          |     |    |          |    |___PEF   
   |          |     |    |          |___HS
   |          |     |    |          |    |___H1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD
   |          |     |    |          |    |___He1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD   
   |          |     |    |          |    |___He2   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD
   |          |     |    |          |    |___O1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___PEF   
   |          |     |    |          |    |___PAD
   |          |     |    |          |         |___HS
   |          |     |    |          |___RPA
   |          |     |    |               |___H1
   |          |     |    |               |    |___PEF
   |          |     |    |               |___He1
   |          |     |    |               |    |___PEF
   |          |     |    |               |___He2
   |          |     |    |               |    |___PEF
   |          |     |    |               |___O1
   |          |     |    |               |    |___PEF 
   |          |     |    |___DWP
   |          |     |    |     |___PCOR
   |          |     |    |          |___FX
   |          |     |    |          |___ST
   |          |     |    |
   |          |     |    |___EDI
   |          |     |    |     |___MP
   |          |     |    |     |___SPIN   
   |          |     |    |   
   |          |     |    |___EFW
   |          |     |    |     |___3D_Drift_Velocity
   |          |     |    |     |    |___GSE
   |          |     |    |     |    |___ISR2
   |          |     |    |     |___E_Field
   |          |     |    |     |    |___2D
   |          |     |    |     |    |    |___ISR2
   |          |     |    |     |    |___3D
   |          |     |    |     |    |    |___GSE
   |          |     |    |     |    |    |___ISR2
   |          |     |    |     |___Internal_Burst_Mode
   |          |     |    |     |    |___2D_Electric_Field
   |          |     |    |     |    |___3D_MagneticField
   |          |     |    |     |    |___Spacecraft_Potential
   |          |     |    |     |___SC_Potential
   |          |     |    |
   |          |     |    |___FGM
   |          |     |    |     |___SPIN
   |          |     |    |     |___5VPS
   |          |     |    |     |___FULL
   |          |     |    |   
   |          |     |    |___PEACE
   |          |     |    |     |___MOMENTS
   |          |     |    |     |___PITCH
   |          |     |    |         |___SPIN
   |          |     |    |              |___DEFlux
   |          |     |    |              |___DPFlux
   |          |     |    |              |___PSD
   |          |     |    |
   |          |     |    |___RAPID
   |          |     |    |     |___OmniDirectionalDistribution
   |          |     |    |          |___DifferentialFlux
   |          |     |    | 
   |          |     |    |___STAFF
   |          |     |    |     |___PSD
   |          |     |    |     |___PPP   
   |          |     |    |     |___CWF/GSE
   |          |     |    |     |___CS
   |          |     |    |          |___HBR
   |          |     |    |          |___NBR
   |          |     |    |    
   |          |     |    |___WBD
   |          |     |    |     |___BM2  
   |          |     |    |
   |          |     |    |___WHISPER
   |          |     |          |___ELECTRON_DENSITY
   |          |     |          |___PSD
   |          |     |          |    |___ACTIVE
   |          |     |          |    |___NATURAL
   |          |     |          |    |___PASSIVE_ACTIVE
   |          |     |          |___WAVE_FORM_ENERGY
   |          |     |
   |          |     |___C4
   |          |     |    |___ASPOC
   |          |     |    |     |___IONC
   |          |     |    |     |___IONS
   |          |     |    |   
   |          |     |    |___CIS 
   |          |     |    |     |___CODIF
   |          |     |    |          |___1D
   |          |     |    |          |    |___PEF   
   |          |     |    |          |___HS
   |          |     |    |          |    |___H1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD
   |          |     |    |          |    |___He1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD   
   |          |     |    |          |    |___He2   
   |          |     |    |          |    |    |___CS
   |          |     |    |          |    |    |___PEF
   |          |     |    |          |    |    |___PF
   |          |     |    |          |    |    |___PSD
   |          |     |    |          |    |___O1
   |          |     |    |          |    |    |___Moments   
   |          |     |    |          |    |    |___PEF   
   |          |     |    |          |    |___PAD
   |          |     |    |          |         |___HS
   |          |     |    |          |         |___LS   
   |          |     |    |          |___RPA
   |          |     |    |               |___H1
   |          |     |    |               |    |___PEF
   |          |     |    |               |___He1
   |          |     |    |               |    |___PEF
   |          |     |    |               |___He2
   |          |     |    |               |    |___PEF
   |          |     |    |               |___O1
   |          |     |    |               |    |___PEF    
   |          |     |    |___DWP
   |          |     |    |     |___PCOR
   |          |     |    |          |___FX
   |          |     |    |          |___ST
   |          |     |    |   
   |          |     |    |___EFW
   |          |     |    |     |___3D_Drift_Velocity
   |          |     |    |     |    |___GSE
   |          |     |    |     |    |___ISR2
   |          |     |    |     |___E_Field
   |          |     |    |     |    |___2D
   |          |     |    |     |    |    |___ISR2
   |          |     |    |     |    |___3D
   |          |     |    |     |    |    |___GSE
   |          |     |    |     |    |    |___ISR2
   |          |     |    |     |___Internal_Burst_Mode
   |          |     |    |     |    |___2D_Electric_Field
   |          |     |    |     |    |___3D_MagneticField
   |          |     |    |     |    |___Spacecraft_Potential
   |          |     |    |     |___SC_Potential
   |          |     |    |
   |          |     |    |___FGM
   |          |     |    |     |___SPIN
   |          |     |    |     |___5VPS
   |          |     |    |     |___FULL
   |          |     |    |   
   |          |     |    |___PEACE
   |          |     |    |     |___MOMENTS
   |          |     |    |     |___PITCH
   |          |     |    |          |___SPIN
   |          |     |    |               |___DEFlux
   |          |     |    |               |___DPFlux
   |          |     |    |               |___PSD
   |          |     |    |
   |          |     |    |___RAPID
   |          |     |    |     |___OmniDirectionalDistribution
   |          |     |    |          |___DifferentialFlux
   |          |     |    |    
   |          |     |    |___STAFF
   |          |     |    |     |___PSD
   |          |     |    |     |___PPP   
   |          |     |    |     |___CWF/GSE
   |          |     |    |     |___CS
   |          |     |    |          |___HBR
   |          |     |    |          |___NBR
   |          |     |    |   
   |          |     |    |___WBD
   |          |     |    |     |___BM2 
   |          |     |    |
   |          |     |    |___WHISPER
   |          |     |          |___ELECTRON_DENSITY
   |          |     |          |___PSD
   |          |     |          |    |___ACTIVE
   |          |     |          |    |___NATURAL
   |          |     |          |    |___PASSIVE_ACTIVE
   |          |     |          |___WAVE_FORM_ENERGY
        
  
   
      	

```
