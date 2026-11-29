# Hybrid Electric Vehicle Energy Management

*Optimal Control of Hybrid Electric Vehicle Battery Discharge*

- [**Paper**](./hev.pdf) (9 pages)

A four-person group research project for ENGN4628 at the ANU.

This report details the design and implementation of an optimised Energy Management System (EMS) for a Hybrid Electric Vehicle (HEV). Due to increases in petrol prices over recent years, optimising vehicular operational costs has become increasingly important; especially for those with low income and high expenses, such as university students. In this paper, an offline EMS is proposed and numerically validated with raw data recorded from a trip from Tuggeranong to the Australian National University (ANU) Acton campus. The system dynamics of the car use a non-linear model from which a power requirement is derived for the vehicle at each time interval. An initial solution was found, though this was deemed trivial as it simply made the electric motor fully discharge the battery at any point in the drive indiscriminately. Efficiency curves for each engine were then incorporated, allowing the EMS to prioritise battery discharge at instances with low internal combustion engine (ICE) efficiency, though there were still limitations found in the approach. Future works can build upon this research by incorporating more complex models of battery dynamics, translating the cost function to real-world cost metrics, improving model accuracy, and adapting the solution to be capable of online operation. Despite these limitations, the model provides effective optimisation of the battery discharge of a HEV vehicle.
