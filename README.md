# Jacobina-Seismic-Discrimination — Description of the developed codes
To achieve the results of our article on the elaboration and discrimination of events in the municipality of Jacobina, we developed four codes.

1. Event detection and extraction of LPC coefficients_ Case of March 4, station 1, JAC1_063.ipynb

This code handles the processing of seismic data in order to use PhaseNet for extracting the phases of the events, based on the code section (Phase extraction using PhaseNet), who was developed to be executed in a Linux terminal . Then, using these phases, we proceed with event detection and the extraction of LPC coefficients, specifically for the case of day 4 (063).

2. GaMMA_location_March2022.ipynb

This code builds the catalog with all the phases found by PhaseNet.

3. Final_TabelaLPC_classification.ipynb

This code builds the table of events classified as probable detonations and induced earthquakes, based on the reference catalog prepared by LabSis at UFRN.

4. k_fold_ClassificationLPC_Eventos

This code classifies these events using supervised learning models, in order to compare their performance and identify the best model for this discrimination.                    
