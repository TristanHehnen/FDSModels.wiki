Welcome to the FDSModels wiki!

This repository is a collection of various input files for the [Fire Dynamics Simulator FDS](https://www.nist.gov/services-resources/software/fds-and-smokeview). These input files are, in a way, show cases.


## McCaffrey Plume

Plume equations are important models in the field of fire safety engineering. They are used in hand calculations and zone models, to assess and design smoke control measures for facilities during fire risk assessments. One well known, and widely used, plume model is the "McCaffrey Plume". 

McCaffrey performed experiments with a natural gas burner. He measured gas temperatures and velocities in the near field of purely buoyant diffusion flames. Based on center line measurements and photographs, into three distinct regions: continous flame, intermittend and plume. Different energy release rates were scaled to a "universal" fire, with length and velocity normalised by the energy release as $$^z/_Q^{^2/_5}$$ and  respectively. \\(inline\\), \\[ display \\] 
$ \sum_{\forall i}{x_i^{2}} $

### Simulation input:
Simple representation of McCaffreys experiments on purely buoyant diffusion flames. The mesh consists of cube-shaped cells with an edge length of 2 cm. 

McCaffrey, Bernard J., *Purely Buoyant Diffusion Flames: Some Experimental Results*, National Bureau of Standards,  NBSIR 79-1910, 1979-10-01, URL: https://archive.org/details/purelybuoyantdif7919mcca


## Pandya Weinberg Burner

Counter-flow diffusion flame burner.

T.P. Pandya and F.J. Weinberg, *The Study of the Structure of Laminar Diffusion Flames by Optical Methods*, Symposium (International) on Combustion, Volume 9 Issue 1, pp. 587-596, 1963, URL: https://doi.org/10.1016/S0082-0784(63)80068-5

 T. P. Pandya and F. J. Weinberg, *The Structure of Flat, Counter-Flow Diffusion Flames*, Proceedings of the Royal Society of London. Series A, Mathematical and Physical Sciences, Volume 279 Issue 1379, pp. 544-561, 1964, URL: http://www.jstor.org/stable/2414698 

## Wolfhard Parker Burner

Was used to study the structure of the reaction zone of diffusion flames. Two inlet pipes with a rectangular cross section of 50 mm * 7 mm, where mounted next to each other so that the long edges were touching at the lower end of the apparatus. One of these inlets provided a stream of oxygen, while the other provided a combustible gas, hydrogen or ammonia. Both inlets were positioned within an enclosure that allowed at stream of nitrogen to flow around both inlets and the combustion region, in the same direction as the as the upward combustion products. Thus, a flat flame could be created such that the reaction zones could be studied via spectroscopy measurements.

The simulation file contains two VENTs at the bottom in the same orientation as the experiement. Gas flow velocities are set to 20 cm/s.

H. G. Wolfhard and W, G. Parker, *A New Technique for the Spectroscopic Examination of Flames at Normal Pressures*, The Proccedings Of The Physical Society Vol - 62, pp. 722-730, 1949, URL: https://archive.org/details/in.ernet.dli.2015.25799