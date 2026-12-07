# grad-lab-project-Georgia
IMGS-609 Project Repo

**HydroLight Simulations for Chlorophyll-a Retrieval from Inland Waters - Therese Georgia**

For my Qualifying Exam project, I am developing algorithms for chlorophyll retrieval from inland waters based on Landsat 10 capabilities. I plan on using HydroLight (through Python) to simulate various in-water constituent levels to train and test my algorithm on (before moving to non-simulated data after the QE process). 

For the Grad Lab project, I want to run the HydroLight simulations with the varying levels of Chl-a, CDOM, and TSS in the water to generate representative samples, along with spectrally resampling the hyperspectral simulations to match the resolution of Landsat 10. 

- [ ] Convert Python code from EcoLight capabilities to HydroLight capabilities
- [ ] Run simulations for four different constituent levels
- [ ] Create plots of simulation outputs

**Next Steps:**

One goal for this week is to finish updating the Python code from EcoLight to HydroLight so that I can run the simulations.

**Reflection**

A commit captures the state of my code at different times, saving the changes (along with showing the changes) along the way. 

Using a branch instead of editing main directly allows for main to stay stable and bug-free, while the branches can be used to isolate and de-bug certain changes. 

An issue tracks a problem or idea, while a pull request proposes actual code to potentially fix the problem and merge code changes. 

**Updated README 12/06**

For my Qualifying Exam research, I am looking at simulation and algorithm development for inland water applications based on the capabilities of Landsat 10. Initially for this final project, I was going to perform simulations of various in-water constituent levels that I will later train and test my algorithms on. This proved to be a much more involved process that I will need to tackle over winter break. I switched gears a bit and decided to do a chlorophyll-a level estimation algorithm that either does a blue/green band ratio or a red/NIR band ratio depending on the level of turbidity in the water. 

Next semester, my plan is to develop a Mixed Density Network (MDN) model that can estimate the chlorophyll-a levels in inland waters. The model will be trained off of the simulations I develop and tested using other simulations (since Landsat 10 imagery is not available yet, we only know the capabilities that it is going to have). Historically, simple band ratio algorithms have been used to estimate the chlorophyll levels in water. 

A blue/green band ratio is typically used on open/clear water, where the spectrum is dominated by the presence of phytoplankton. However, this band ratio does not perform well in inland waters due to their optically complex nature. It was found that a red/NIR band ratio algorithm provides a more accurate estimate in optically complex inland waters. Recent work has shown that a machine learning model, such as an MDN, tackles the complexities present in inland waters much better than a simple band ratio is capable of. Providing accurate retrievals of inland water constituents has always been a challenge, but the capabilities present in Landsat 10 should take us further than we have been able to go before.
