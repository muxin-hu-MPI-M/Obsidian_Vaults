---
tags:
  - project/surfwaves
  - wave/surface_wave
  - ICON-O
  - ICON/experiment
Last Eddited: 2026-08-31
---

# Plan
## Overall scientific storyline

| ==Central Research question==                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| How does the ocean reorganize its three-dimensional circulation in response to surface Stokes forcing, and what are the consequences for ocean heat redistribution despite substantial Stokes–Eulerian compensation?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ==🟢**STAGE I: Global and regional Stokes-Eulerian compensation**==                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Central question**<br>How effectively does the ocean compensate direct Stokes transport?<br><br>**Sub-questions**<br>- To what extent is direct Stokes transport compensated by the induced Eulerian response in terms of volume and heat transport? <br>- How is compensation distributed vertically throughout the ocean? <br>- How does compensation vary across regions, seasons and spatial scales? <br>- Where is compensation particularly effective or incomplete?<br><br>**Scientific contribution**<br>A systematic global and regional quantification of Stokes–Eulerian compensation in volume and heat transport, establishing the magnitude and structure of the residual response.                                                                                                                                                                                                                                                                                                                                                                                 |
| What circulation remains beyond primary compensation?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ==🟢**STAGE II: Three-dimensional shallow ocean circulation adjustment**==                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Central question**<br>What circulation changes emerge despite substantial Stokes–Eulerian compensation, and what drives them?<br><br>**Sub-questions**<br>- What are the strength, vertical structure and geographical distribution of the residual shallow overturning?<br>- What are the regional three-dimensional circulation patterns and volume transport pathways?<br>- What dynamical processes drive and maintain the residual circulation?<br>- How does the circulation adjustment connect upper and deeper horizontal heat transport through vertical advection? <br>- What explains the regional differences, seasonal variability and hemispheric asymmetry?<br>    <br>**Scientific contribution**<br>Establish the connection between local wave–current interactions and large-scale three-dimensional ocean circulation adjustment, identifying the dynamical mechanisms and regional transport pathways beyond primary compensation.                                                                                                                           |
| What are the thermal consequences of the circulation adjustment?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ==🟢**STAGE III: Residual heat redistribution and thermal consequences**==                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Central question**<br>What heat redistribution survives the compensation, and how important is it for the ocean's thermal state?<br><br>**Sub-questions**<br>- How much residual three-dimensional advective heat convergence remains across different regions and depths?<br>- How do circulation changes and temperature-field adjustments contribute to the residual heat advection?<br>- What generates the multiscale and wave-like structures in column-integrated heat convergence?<br>- How are the residual advective heating and cooling tendencies accommodated by turbulent mixing, surface heat exchange and heat storage?<br>- What are the implications for SST, stratification, ocean heat content and ventilation?<br>- How statistically robust and physically significant are these responses?<br><br>**Scientific contribution**<br>Explain the mechanisms and quantify the thermal consequences of residual heat redistribution, establishing whether substantial Stokes–Eulerian compensation conceals meaningful changes in the ocean's thermal structure. |
## Analysing plan
### Stage I — Global and regional Stokes–Eulerian compensation
- [x] Quantify Stokes–Eulerian heat transport and convergence compensation, including its vertical, seasonal and spatial-scale dependence.
- [ ] Quantify volume transport and convergence compensation globally and regionally.
- [ ] Compare volume and heat transport compensation and identify where compensation remains incomplete.
- [ ] Test robustness against internal variability and numerical reconstruction errors.

### Stage II — Three-dimensional shallow ocean circulation adjustment
- [x] Identify the shallow Lagrangian overturning anomaly and associated vertical heat transport response.
- [x] Decompose global and basin-specific MOC anomalies into Stokes and Eulerian contributions.
- [ ] Identify the vertical and geographical structure of residual circulation.
- [ ] Quantify regional volume transport pathways and vertical closure.
- [ ] Diagnose momentum and vorticity balances, particularly Ekman–Stokes adjustment and turbulent momentum flux.
- [ ] Investigate seasonal dependence, regional differences and hemispheric asymmetry.

### Stage III — Residual heat redistribution and thermal consequences
- [x] Quantify horizontal–vertical advective heat compensation and identify residual advective heating and cooling tendencies.
- [ ] Quantify regional heat redistribution across different depth ranges.
- [ ] Decompose heat advection into dynamical, thermodynamic and interaction contributions.
- [ ] Close regional heat budgets, including vertical mixing, surface heat exchange and heat storage.
- [ ] Investigate changes in SST, stratification, subduction and OHC.
- [ ] Identify the origin and significance of the wave-like residual.

---
# Note
## [[2026-12-08]] T anomaly decomposition: Spice & Heave
> [!Quote] “The spice and heave framework (Bindoff and McDougall 1994) has been used to differentiate the role of air–sea fluxes onto subducted along-isopycnal properties from isopycnal displacements, due either to changes in water mass formation or to dynamical wind-driven changes, in hydrographic sections.” (Clément et al., 2022, p. 4886)

Previously we found that the subsurface temperature anomaly hugs the “curvy” mixed layer depth and follows the pycnoclines. **This is a strong indicator that the warming is isopycnal (following density layers) or advective, rather than purely diffusive**. In addition, the "curvy" MLD marks the exact boundary where ventilated waters leave the turbulent surface layer and enter the stratified ocean interior. All of these motivates the idea to decompose the temperature anomaly into different mechanisms.

Following an observationally motivated method (Bindoff and McDougall 1994), we can decompose temperature anomalies at each locations into their spice and heave components:
- **Spice** relates to along-isopycnal temperature (and salinity) anomalies without net density change. It results from changes of air-sea fluxes where isopycnals outcrop and from changes in mixing processes along isopycnals
- **Heave** results from across isopycnal anomalies and diabatic heat flux, due for example to diapycnal mixing or varying water mass formation, and also results from adiabatic water mass rearrangement, all of which are associated with isopycnal displacement.

Script: `/home/m/m301254/project_surfwaves/scripts/mux2611/mux2611_r2b7_calc_to_decomp.py`
The script uses `noStokes` as the reference and `withStokes` as the target. At each target depth $z$, it finds the depth $z_r$ in the `noStokes` column with the **same potential density**:
$$ \sigma_{0,\mathrm{no}}(z_r)=\sigma_{0,\mathrm{with}}(z). $$
It linearly interpolates the `noStokes` potential temperature at that depth to obtain $\theta_r=\theta_{\mathrm{no}}(z_r)$. The two saved contributions are
$$ \boxed{ \begin{aligned} \text{Spice}(z) &= \theta_{\mathrm{with}}(z)-\theta_r,\\ \text{Heave}(z) &= \theta_r-\theta_{\mathrm{no}}(z). \end{aligned} } $$
**Spice** compares temperatures on the same density surface. **Heave** compares two depths in the reference temperature profile. At every valid match, their sum gives the fixed-depth response $\theta_{\mathrm{with}}(z)-\theta_{\mathrm{no}}(z)$.
The heave file also stores the first-order approximation as `linear_heave`, with depth positive downward:
$$ \text{Linear heave}(z)=-(z-z_r)\, \left.\frac{\partial\theta_{\mathrm{no}}}{\partial z}\right|_z . $$

> [!Warning] However, **some studies restrict the spice-heave decomposition to below the mixed layer**. Clément et al. (2022), for example, used the deepest mixed-layer depth over the simulation at each location as their cutoff. Clément et al. (2020) evaluated the decomposition _at_ the winter mixed-layer base to study the properties of water entering the ocean interior.

The main reason is **weak vertical density stratification**. In the mixed layer, nearly the same density can occur over many metres. 
- A small density change can then produce a large change in the inferred matching depth, or the density surface can outcrop in one run and have no nearby counterpart in the other. 
- Consequently, a very small density anomaly can produce a large diagnosed displacement of the matching density surface.
- Finite heave avoids applying a single local temperature gradient over the whole displacement, but it still depends on a meaningful density match.
## [[2026-12-06]] Anomalous MOC implication: zonal T anomaly
Zonal-mean T anomaly + Pycnocline + MOC anomaly
![[Pasted image 20261208131403.png]]
Zonal-mean T anomaly + Pycnocline + MOC anomaly
![[Pasted image 20261208131254.png]]
> [!Important] **Interpretation**
> - **Anomalous warming signals emerge near or below the mixed layer and follow the pycnocline during local summer and autumn in both mid-latitudes**
> 	- The temperature anomaly magnitudes can reach to 0.1-0.15 K across 30 degrees in latitude during local autumn.
> 	- Over the SH mid-latitudes (30-60 S), the temperature anomaly appears in latitude band where found the shallow overturning anomaly; This coincident is not found in the NH
> - **Corresponding mixed layer cooling anomaly emerges during the same seasons where we found the subsurface warming;** 
> 	- This is also reflected in the surface heat flux anomaly: Anomalous downward heat flux are found in mid-latitudes during local summer and autumn
> - **The subsurface temperature anomalies are subsequently reentrained as the mixed layer deepens in winter and spring**; The mixed layer cooling anomaly transit to weak warming anomaly
> - However, the largest temperature anomaly are not found when we have the strongest shallow overturning anomaly, which is local winter.

## [[2026-12-04]] Theory-based MOC vs Observed MOC
- Annual
![[Pasted image 20261204182211.png]]
- Seasonal
![[Pasted image 20261204182233.png]]
Summary:
- **Global annual and seasonal agreement.** The theory captures the annual spatial pattern well ($r=0.982$) and gives an RMS amplitude **13% smaller** than the reconstruction. Both the RMS ratio and gain are below one in every season. JJA has the highest pattern correlation and lowest normalized RMSE. DJF has the weakest relative agreement, and SON has the largest absolute RMSE.
- **Midlatitudes.** Pattern agreement is consistently stronger in 30–60°S than in 30–60°N. In the annual 20–150 m window, the theory is **16–17% weaker in RMS amplitude** in both bands. The largest annual band-mean discrepancies lie below the reconstructed peaks, at **40.6 m in the south** and **47.0 m in the north**. In the southern band, the JJA and SON discrepancies peak at the **54.1 m** Stokes-layer base. The strongest southern anomalies occur in JJA and SON, and the strongest northern midlatitude anomalies occur in DJF and MAM.
- **Subtropics.** In DJF and MAM, the theory weakens the near-surface peaks and brings in the opposite-signed branch too shallowly. The shallow 5–30°N response reverses from **negative in DJF and MAM** to **positive in JJA and SON**. The theory captures that reversal. In JJA and SON, the shallow positive response occurs in both subtropical bands, with the theory **too weak in the south and too strong in the north**.
## [[2026-12-03]] Estimate turbulent stress
Recall the potential theory on the overturning anomaly (Equation (6)):
$$ \boxed{ \Delta\Psi^L(y,z) \approx \frac{1}{\rho_0f(y)} \int_{x_W}^{x_E} \Delta\tau_x(x,y,z)\,dx }$$
where the vertical momentum diffusion as a turbulent stress (as designed in ICON)
$$\boldsymbol \tau= \rho_0 A^v \frac{\partial \mathbf v^E}{\partial z}$$
where:
$$\tau_x = \rho_0 A^v \frac{\partial u^E}{\partial z}, \qquad \tau_y = \rho_0 A^v \frac{\partial v^E}{\partial z}$$
**The $A^v$ is the momentum viscosity at each interior cell interface’s edge. This is because the prognostic velocity in ICON lies in the cell edges, so dose the vertical gradient $\frac{\partial u^E}{\partial z}$.**

But at each model step, ICON first computes the coefficient at the interface cell centre:
$$A^v_{\mathrm{cell}} =\min\!\left(100\ \mathrm{m^2\,s^{-1}},\ 0.1\,L_{\mathrm{mix}}\sqrt{\max(E_{\mathrm{tke,old}},0)}\right).$$
Both runs use TKE mixing with `tke_mxl_choice = 2` and the viscosity floor disabled. The TKE scheme uses this cell-interface coefficient in the shear production $A^v_{\mathrm{cell}}|\partial_z\mathbf u^E|^2$, saved as `tke_Tspr`. 

==Noticed that ICON use the pre-update TKE to compute viscosity==. Since we have the total tendency `tke_Ttot` for the TKE, the pre-update TKE for each step is:
$$ \texttt{tke\_Ttot} =\frac{E_{\rm after}-E_{\rm before}}{\Delta t}. $$
Taking matching monthly means preserves this linear identity:
$$\overline{E_{\rm before}} =\overline{E_{\rm after}} -1200\,\overline{\texttt{tke\_Ttot}}.$$
So this estimates the mean of the **pre-update states within the same month**.

**ICON then takes the arithmetic mean of the two neighbouring cell values at each wet interior edge interface.** ==That edge coefficient, `A_veloc_v`, enters the implicit momentum diffusion.== In `withStokes`, the solver applies it to the Eulerian velocity. In `noStokes`, the ocean velocity is already Eulerian.

which can be output directly, but not output in the `mux2611` group. However, we can estimate it using the current output.

Workflow
- Estimate the $A^v_{cell}$ at horizontal cell centre and the vertical layer interface
- Take the arithmetic mean of the two cells that share the edge at the same depth interface
	- This is different from project vectors at cell centres to edges as viscosity $A^v$ is a scalar
	- Arithmetic mean gives identical weights on the both cells sharing the edge
	- for Vector projection, the `cell2edges` uses the grid geometry to obtain the signed velocity component normal to the edge
 - Project the archived Eulerian velocity to the edge at the two neighbouring layer centres, take its vertical difference using the stretched edge spacing
 - Multiply the vertical difference by the edge viscosity → edge-normal stress
 - Equation (6) uses the **zonal** stress on a straight latitude section. For our native staircase sections, the corresponding quantity is the section-normal projection of $\hat{\mathbf z}\times\boldsymbol\tau$.
 - Calculate at each time step, then apply the same strategy when we calculate the zonal-integral for latitude bin, this would give the $\Delta \Psi^L(Latitude, z)$
 - Take the time-average

We should rotate velocity vector before projecting onto the section normal for equation (6). 
> [!Important] Steps:
> - **Compute viscosity at the cell interfaces.** Apply the TKE closure in each cell, then take the equal-weight mean of the two neighbouring cells at the same wet edge interface.
> - **Compute the shear needed for the section.** Use `eulerian_u/v` in `withStokes` and `u/v` in `noStokes`. At the layer centers above and below each interface, rotate the vector $(u^E,v^E)$ to $(-v^E,u^E)$ and apply the same `cell2edges` projection as before, using velocity directly. Take the upper-minus-lower difference and divide by the stretched distance between the layer centers. Multiplying by $\rho_0 A^v_e$ gives $q_e=(\hat{\mathbf z}\times\boldsymbol\tau)\cdot\hat{\mathbf n}_e$, the stress component needed on the staircase section. Projecting the original velocity gives the edge-normal stress used in the momentum solver, a different component.
> - **Subtract the runs and sum along the same native sections as the MOC.** At each depth interface, use the signed edge lengths and retain the measured surface correction from `TopBC_SurfStress_u/v`:$$ \widehat{\Delta\Psi}^{L}_{\tau}(\phi,z) =\frac{10^{-6}}{\rho_0 f(\phi)} \sum_{e\in\mathcal S_\phi(z)} \sigma_e L_e\, \big[\Delta q_e(z)-\Delta q_{e,\mathrm{sfc}}\big] \quad\text{in Sv}. $$Equation (6) already gives the transport **integrated from the surface to $z$**, so this sum gives one stream-function value per latitude and interface.
> 	- here we can also assumes $\Delta q_{e,\mathrm{sfc}}\approx 0$ as the Assumption 2; however, we can also quantify the difference in the surface stress contributes in Sv on the same sections 
> - **Average the monthly section estimates** into the annual and seasonal climatologies, using the same months and weights as the reconstructed MOC.

## [[2026-12-02]] ERA5 wind stress applied to ICON
Previously we discussed the potential theory on the anomalous overturning we found in the upper ocean, and the theory assumes:
> [!Attention] **Now we introduce two main assumptions to simply this Ekman-Stokes balance**:
> 1. The anomalous momentum balance is dominated by Coriolis and vertical momentum diffusion
> 2. `withStokes` and `noStokes` experience the same applied surface momentum stress

Our simulation configurations can largely confirm the assumption 2:
- We select `bulk_wind_stress_type = 0` → which **selects the prescribed stress and leaves the bulk wind stress calculation (depending also on ocean) disabled**
- The stress actually applied to the ocean is saved as `TopBC_SurfStress_u/v`.
	- Over the **ice-free water** it equals the prescribed ERA5 stress
	- In partially ice-covered cells, ICON weights the ERA5 stress by the open-water fraction and adds ice–ocean drag over the ice-covered fraction. Differences in ice cover or relative ice–ocean velocity can therefore change the applied stress.

By using the `TopBC_SurfStress_u/v` for each ocean cell and month, calculating:
$$(\tau_{u,\mathrm{WW}}-\tau_{u,\mathrm{NW}})^2 + (\tau_{v,\mathrm{WW}}-\tau_{v,\mathrm{NW}})^2$$
averaged it with ocean-cell area weights and equal weights per month, then took the square root, find the `withStokes` simulation has the applied surface stress on ocean cells:

| Latitude band                      | RMS of monthly applied-stress difference | Relative to `noStokes` stress RMS |
| ---------------------------------- | ---------------------------------------- | --------------------------------- |
| 30-60 S                            | $9.12\times 10^{-4} Pa$                  | 0.63%                             |
| 30-60 N                            | $1.00\times 10^{-5} Pa$                  | 0.0053%                           |
| 45-55 S around the annual MOC peak | $6.65\times 10^{-4} Pa$                  | 0.66%                             |
> [!Important] Assumption 2 is valid!
> For interpreting the MOC anomaly, it’s reasonable to treat the **applied ocean surface stress as nearly identical** in the two runs. The prescribed ERA5 stress was identical, and the applied-stress difference was under 0.7% of the control RMS in both 30–60° bands and about 0.005% near the Southern Ocean MOC peak.
## [[2026-12-01]] Potential theory on overturning
Starting from the WAB momentum equation:
$$\frac{\partial \mathbf{v}^L}{\partial t} + (f+ \omega^L)\vec{z} \times \mathbf{v}^L + \frac{\nabla_h |\mathbf{v}^L|^2}{2}+ w^L \frac{\partial \mathbf{v}^L}{\partial z} + \frac{1}{\rho_0}\nabla_h p  - D_h \mathbf{v}^L - \frac{\partial}{\partial z} \mathrm{A}^{\mathrm{v}} \frac{\partial}{\partial z} \mathbf{v}^E - \zeta^s \vec{z} \times \mathbf{v}^L - \frac{\partial \mathbf{v}^s}{\partial t} = 0$$
Express vertical momentum diffusion as a turbulent stress (as designed in ICON)
$$\boldsymbol \tau= \rho_0 A^v \frac{\partial \mathbf v^E}{\partial z}$$
where:
$$\tau_x = \rho_0 A^v \frac{\partial u^E}{\partial z}, \qquad \tau_y = \rho_0 A^v \frac{\partial v^E}{\partial z}$$
The vertical momentum diffusion term can therefore be expressed as:
$$\frac{\partial}{\partial z} \left(A^v\frac{\partial\mathbf v^E}{\partial z}\right) = \frac{1}{\rho_0}\frac{\partial\boldsymbol\tau}{\partial z}.$$

Note that $\boldsymbol\tau$ is the turbulent stress under the momentum-equation sign convention. The upward turbulent momentum flux has the opposite sign.

For convenience, define all the remaining momentum terms, excluding the planetary Coriolis term and vertical momentum diffusion, as
$$\begin{aligned} \mathbf R={}& \frac{\partial\mathbf v^E}{\partial t}+(\omega^L-\zeta^s) \hat{\mathbf z}\times\mathbf v^L+\nabla_h\frac{|\mathbf v^L|^2}{2} +w^L\frac{\partial\mathbf v^L}{\partial z}+\frac{1}{\rho_0}\nabla_hp -D_h\mathbf v^L. \end{aligned}$$
> [!Important]
> The momentum equation becomes $$\boxed{ f\hat{\mathbf z}\times\mathbf v^L = \frac{1}{\rho_0} \frac{\partial\boldsymbol\tau}{\partial z} -\mathbf R } \tag{1} $$

At this point, we have not neglected any momentum terms from your supplied formulation.
Define
$$ \Delta(\cdot)=(\cdot)_{\rm WW}-(\cdot)_{\rm NW}. $$
For WW:
$$ f\hat{\mathbf z}\times\mathbf v^L_{\rm WW} = \frac{1}{\rho_0} \frac{\partial\boldsymbol\tau_{\rm WW}}{\partial z} -\mathbf R_{\rm WW}. $$
For NW:
$$ f\hat{\mathbf z}\times\mathbf v^L_{\rm NW} = \frac{1}{\rho_0} \frac{\partial\boldsymbol\tau_{\rm NW}}{\partial z} -\mathbf R_{\rm NW}. $$
> [!Important]
> Subtracting the two equations gives $$ \boxed{ f\hat{\mathbf z}\times\Delta\mathbf v^L = \frac{1}{\rho_0} \frac{\partial\Delta\boldsymbol\tau}{\partial z} -\Delta\mathbf R } \tag{2} $$

where the ==**total transport velocity response:**==
$$ \Delta\mathbf v^L = \mathbf v^L_{\rm WW}-\mathbf v^L_{\rm NW}. $$
Since NW has no Stokes drift,
$$ \boxed{ \Delta\mathbf v^L =\Delta\mathbf v^E+\mathbf v^s. } $$
Importantly, Equation (2) also holds after time averaging:
$$ f\hat{\mathbf z}\times\Delta\overline{\mathbf v^L} = \frac{1}{\rho_0} \frac{\partial\Delta\overline{\boldsymbol\tau}}{\partial z} -\Delta\overline{\mathbf R}. $$
For simplicity, I omit the overbars in the following derivation, but the quantities can represent your annual or seasonal climatologies.

> [!Math]
> Here, if we go back to the diffusion expression: $$ f\hat{\mathbf z}\times\Delta\mathbf v^L = (\frac{\partial}{\partial z}A^v\frac{\partial \Delta \mathbf v^L}{\partial z} - \frac{\partial}{\partial z}A^v\frac{\partial \mathbf v^s}{\partial z}) -\Delta\mathbf R$$
> the term: $$\frac{\partial}{\partial z}A^v\frac{\partial \mathbf v^s}{\partial z}$$ is served as an effective Stokes forcing on this balance

Now integrate equation (2) with depth:
$$\int^{0}_{z}f\hat{\mathbf z}\times\Delta\mathbf v^L\;dz= \int^{0}_{z} \frac{1}{\rho_0} \frac{\partial\Delta\boldsymbol\tau}{\partial z}\;dz - \int^{0}_{z} \Delta\mathbf R\; dz$$
Define the vertical integrated anomalous two-dimensional volume transport (in both direction):
$$\Delta \mathbf M^L = \int^{0}_{z}\Delta\mathbf v^L\;dz$$
The equation can be rewritten as: $$f\hat{\mathbf z}\times \Delta \mathbf M^L= \frac{1}{\rho_0}[\Delta \boldsymbol \tau(z')]^{0}_{z} - \int^{0}_{z} \Delta\mathbf R\; dz$$
Using fundamental theorem of calculus, $$\boxed{f\hat{\mathbf z}\times \Delta \mathbf M^L= \frac{\Delta \boldsymbol \tau(0)-\Delta \boldsymbol \tau(z)}{\rho_0} - \int^{0}_{z} \Delta\mathbf R\; dz} \tag{3}$$

Now taking the zonal component of the equation (3):
$$-f \Delta \mathbf M^L_y= -\frac{\Delta \boldsymbol \tau(0)-\Delta \boldsymbol \tau(z)}{\rho_0} + \int^{0}_{z} \Delta\mathbf R\; dz$$
> [!Important]
> Rewrite it we obtains: $$\boxed{\Delta \mathbf M^L_y=\int^{0}_{z}\Delta v^L(z')\;dz'= \frac{\Delta \tau_x(z)-\Delta \tau_x(0)}{\rho_0 f} + \frac{1}{f}\int^{0}_{z} \Delta\mathbf R_x(z')\; dz'} \tag{4}$$

It tells us that the anomalous meridional volume transport above a given depth is related to:
1. The difference in anomalous zonal turbulent stress between the surface and that depth.
2. The vertically integrated contribution of the remaining zonal momentum terms.
Here I have used a fixed upper boundary $z=0$. For the free-surface model we have, the exact transport budget should account for the actual surface height and layer thicknesses in each experiment.

> [!Attention] **Now we introduce two main assumptions to simply this Ekman-Stokes balance**:
> 1. The anomalous momentum balance is dominated by Coriolis and vertical momentum diffusion
> 2. `withStokes` and `noStokes` experience the same applied surface momentum stress
> 	- update [[2026-12-02]]: Yes. `withStokes` and `noStokes` applied the same stress `TopBC_SurfStress_u/v` on the **ice-free water**. While in partially ice-covered cells, the applied stress depends on ice cover and relative ice-ocean velocity. → This can therefore potentially breaks the assumption

Assumption 1 gives:
$$\mathbf \Delta R\approx 0$$
This means that the changes in the following terms are relatively small in the relevant integrated momentum balance:
- Momentum acceleration.
- Horizontal and vertical momentum advection.
- Relative-vorticity terms.
- Horizontal pressure gradients.
- Horizontal momentum diffusion.
The anomalous momentum equation then reduces to
$$f\hat{\mathbf z}\times\Delta\mathbf v^L \approx \frac{1}{\rho_0} \frac{\partial\Delta\boldsymbol\tau}{\partial z}.$$
Equation (4) becomes
$$\Delta M_y^L(x,y,z) \approx \frac{\Delta\tau_x(z)-\Delta\tau_x(0)} {\rho_0f}.$$

Assumption 2 gives surface momentum stress is identical in the two experiments,
$$ \tau_{x,\rm WW}(0)=\tau_{x,\rm NW}(0), $$
then
$$ \Delta\tau_x(0)=0. $$
Therefore,
$$ \boxed{ \Delta M_y^L(x,y,z) \approx \frac{\Delta\tau_x(x,y,z)} {\rho_0f} } \tag{5} $$
or equivalently,
$$ \boxed{ \int_z^0\Delta v^L(x,y,z')\,dz' \approx \frac{\Delta\tau_x(x,y,z)} {\rho_0f}. } $$
We have now obtained a local relationship between the vertically integrated meridional transport anomaly and the anomalous turbulent zonal stress at depth $z$.

Define the meridional overturning streamfunction using a surface-downward integration convention:
$$ \Psi^L(y,z) = \int_{x_W}^{x_E} \int_z^0v^L(x,y,z')\,dz'\,dx. $$
Its units are
$$ [\Psi^L] = \mathrm{m\,s^{-1}}\times\mathrm m\times\mathrm m = \mathrm{m^3\,s^{-1}}. $$
The difference between WW and NW is
$$ \Delta\Psi^L(y,z) = \int_{x_W}^{x_E} \int_z^0\Delta v^L(x,y,z')\,dz'\,dx. $$
Substitute Equation (5):
$$ \Delta\Psi^L(y,z) \approx \int_{x_W}^{x_E} \frac{\Delta\tau_x(x,y,z)} {\rho_0f}\,dx. $$
At a given latitude, the Coriolis parameter is constant along longitude:
$$ f(y)=2\Omega\sin\phi. $$
Therefore, $f$ can be taken outside the zonal integral:
$$ \boxed{ \Delta\Psi^L(y,z) \approx \frac{1}{\rho_0f(y)} \int_{x_W}^{x_E} \Delta\tau_x(x,y,z)\,dx } \tag{6} $$

## [[2026-11-30]] Reconstruct MOC using velocity fields
Previously we identified the MOC anomaly based on the direct model output `global_moc` (script: `mux2611_r2b7_global_qps`). However, the `global_moc` is calculated online from vertical transport through each layer interface using the physical vertical velocity `w_deriv` that includes the z-star stretching and moving-interface corrections

At each interface, a wet cell contributes $-\rho_0 A_c w_{\mathrm{deriv},c}$. ICON spreads this contribution equally across seven 1° latitude rows using the cell-center row and three neighbors on each side. It then cumulatively sums the rows from north to south, giving the weighted vertical transport north of each latitude.

Since we only saved the `w` instead of `w_deriv`, and we cannot separate the `w` from Eulerian and Stokes separately (limit of the model design), we tried to use the horizontal velocity to reconstruct the volume overturning

Continuity is why the horizontal reconstruction works. ICON’s sign convention gives $$-\int_{\text{north of latitude}} w\,dA= -T_{\text{northward below the interface}}.$$
On the native grid, this follows because fluxes across interior edges cancel when you sum the horizontal divergence over the northern cells

This is the bottom-referenced form of our edge reconstruction. ICON itself computes its coordinate vertical velocity from mass_flux divergence, integrating upward from the seabed.

On the z-star, ICON includes layer-volume changes in that continuity calculation. It then converts the coordinate velocity w to physical `w_deriv` using stretching, interface slope, and interface motion. So a plain bottom-up mass_flux sum approximates the online diagnostic.

> [!Important] How to reconstruct based on the cell-centre velocity fields?
> - script: /home/m/m301254/project_surfwaves/scripts/mux2611/mux2611_r2b7_calc_moc.py
> - using both the velocity fields (including the velocity separation) and mass flux
> - The streamfunction tells you **how much northward transport has accumulated above a depth. Its change between two depths tells you how much transport occurs in the layers between them.**
> - **Reconstruction in our code**:
> 	- At latitude $\phi$, let $E(\phi)$ be the native ICON edges that form the section. The northward transport anomaly in layer $k$, for component $a$, is $$T_{a,k}(\phi)=10^{-6}\sum_{e\in E(\phi)}s_{e,\phi}\,L_e\,M_{e,k}\,\mathcal P_e\!\left(h_k\mathbf u_{a,k}\right).$$
> 	- Here $h_k$ is the cell layer thickness, $\mathcal P_e$ projects the thickness-weighted horizontal velocity onto the edge normal, $L_e$ is edge length, $M_{e,k}$ is the wet-edge mask, and $s_{e,\phi}$ makes transport into the northern region positive. The factor $10^{-6}$ converts $\mathrm{m^3\,s^{-1}}$ to Sv. For the archived check, we use the withStokes − noStokes edge mass_flux directly in place of the projected term.
> 	- At interface $z_j$, we accumulate from the surface down: $$\Psi_a(\phi,z_j)=\sum_{k=0}^{j-1}T_{a,k}(\phi),\qquad \Psi_a(\phi,0)=0.$$
> - **Because depth increases downward, a profile that increases with depth adds northward transport. A profile that decreases adds southward transport.**

## [[2026-11-29]] Effective Stokes layer
The most robust definition is based on the **cumulative Stokes heat, or volume transport vector**:

$$

R(D)=

\frac{

\left\|\mathbf{H}_S^{0:D}-\mathbf{H}_S^{0:H}\right\|_A

}{

\left\|\mathbf{H}_S^{0:H}\right\|_A

},

$$

where the norm combines eastward and northward components and is weighted by ICON cell area.
Define $D_s$ as the shallowest model interface for which $R(D)\leq1\%$ for all deeper levels and all climatological periods.

> [!Important]
> - by checking heat transport, setting the tolerance rate to be 1%, we find the best $D_s$ to be 0:13, level indices is 0-12, while for the volume transport, the best $D_s$ is 0:14, level indices is 0-13.
> - However, defining a common-analysing depth to be 0:13 is reasonable, at that depth, the heat residual is below 1% in every period, while the volume residual is 1.09% annually and 1.18% in SON.

- heat transport R:
![[Screenshot 2026-11-30 at 17.39.20.png]]
- volume transport R
![[Screenshot 2026-11-30 at 17.40.16.png]]

## [[2026-11-29]] Consider both hori/verti advection 
Once both horizontal and vertical advection are considered, we are no longer looking simply at heat transport associated with volume convergence.
Recall that, under incompressibility,
$$ \nabla\cdot(\mathbf u^LT) =T\nabla\cdot\mathbf u^L+\mathbf u^L\cdot\nabla T $$
and since
$$ \nabla\cdot\mathbf u^L=0, $$
we obtain
$$ \boxed{ -\nabla\cdot(\mathbf u^LT) =-\mathbf u^L\cdot\nabla T. } $$
The horizontal and vertical volume convergence contributions cancel through continuity. What remains is the actual advection of temperature.
Therefore, your residual three-dimensional advective heat convergence reflects the interaction between the ocean circulation and the three-dimensional temperature structure.
The WW − NW anomaly can be decomposed into
$$ \begin{aligned} \Delta C^{3D}=-\rho_0c_p\big[& \underbrace{\Delta\mathbf u^L\cdot\nabla T_{\rm NW}} _{\text{Circulation change}}\\ +&\underbrace{\mathbf u^L_{\rm NW}\cdot\nabla\Delta T} _{\text{Temperature gradient change}}\\ +&\underbrace{\Delta\mathbf u^L\cdot\nabla\Delta T} _{\text{Interaction}}\big]. \end{aligned} $$

This expression applies instantaneously; climatological diagnostics must also retain the relevant velocity–temperature covariance.
Consider an ocean layer bounded by a lower interface $z_b$ and an upper interface $z_t$.
The layer-integrated three-dimensional advective heat convergence is
$$ C^{3D}_{[z_b,z_t]} =-\rho_0c_p\int_{z_b}^{z_t} \nabla\cdot(\mathbf u^LT)\,dz. $$
Under incompressibility, this becomes
$$ \boxed{ C^{3D}_{[z_b,z_t]} =-\rho_0c_p\int_{z_b}^{z_t} \mathbf u^L\cdot\nabla T\,dz } $$
Therefore, the decomposition of the WW − NW response can be written as
$$ \boxed{ \begin{aligned} \Delta C^{3D}_{[z_b,z_t]} =-\rho_0c_p\int_{z_b}^{z_t}\big[ &\Delta\mathbf u^L\cdot\nabla T_{\rm NW}\\ +&\mathbf u^L_{\rm NW}\cdot\nabla\Delta T\\ +&\Delta\mathbf u^L\cdot\nabla\Delta T \big]\,dz. \end{aligned} } $$
All three terms have units of W m$^{-2}$ after vertical integration.
And we can further separate horizontal and vertical contributions
Since
$$ \mathbf u^L\cdot\nabla T =\mathbf v^L\cdot\nabla_h T +w^L\partial_zT, $$
we can expand the decomposition into six terms:
$$ \begin{aligned} \Delta C^{3D}_{[z_b,z_t]}=-\rho_0c_p \int_{z_b}^{z_t}\bigg[ &\underbrace{ \Delta\mathbf v^L\cdot\nabla_h T_{\rm NW} +\Delta w^L\partial_zT_{\rm NW} }_{\text{Dynamical}}\\ +&\underbrace{ \mathbf v^L_{\rm NW}\cdot\nabla_h\Delta T +w^L_{\rm NW}\partial_z\Delta T }_{\text{Thermodynamic}}\\ +&\underbrace{ \Delta\mathbf v^L\cdot\nabla_h\Delta T +\Delta w^L\partial_z\Delta T }_{\text{Interaction}} \bigg]dz. \end{aligned} $$
This is particularly useful for your investigation because it allows us to distinguish the effects of anomalous horizontal circulation from anomalous vertical circulation.

## [[2026-11-27]] 30-60 deg volume overturning anomaly
![[Pasted image 20261130171527.png]]
- Global MOC: ICON’s online `global_moc` sums $-\rho_0Aw$ over wet native cells in 1 degree latitude bands, spreads each contribution across seven bands, and accumulates from north to south. 
	- For `z-star` it uses the physical vertical velocity `w_deriv`, different from what we saved monthly coordinate velocity `w`
	- So substituting it skips the moving coordinate correction, the edge-flux reconstruction `mass_flux` gives a closer match than using archived w
	- Strategy: **Use the archived velocity fields for the Stokes–Eulerian split, and use `mass_flux` to check the total.**
- Statistics based on the `global_moc`:
	- Anomaly peak at 49.5°S, 26.85 m: +3.12 Sv (+13.3%)
		- noStokes 23.54 Sv, 
		- withStokes 26.66 Sv 
	- Climatology peak at 49.5°S, 119.10 m
		- noStokes 37.38 Sv
		- withStokes 37.85 Sv
	- ≥2 Sv at 26.85 m: 57.5°S to 39.5°S (18.0° span) 
	- ≥3 Sv at 26.85 m: 52.5°S to 47.5°S (5.0° span) 
	- Annual difference at the peak: +3.09 to +3.17 Sv 
	- **Positive in 34 of 34 years**
- Another more “fair comparisons”:

| Depth window | Hemisphere (30-60) | RMS_anomaly/RMS_CTL | Peak-to-peak ratio |
| ------------ | ------------------ | ------------------- | ------------------ |
| 0-100m       | NH                 | 10.6%               | 13.8%              |
|              | SH                 | 6.8%                | 8.3%               |
| 0-50m        | NH                 | 13.8%               | 13.8%              |
|              | SH                 | 10.9%               | 9.2%               |

## [[2026-11-26]] High-latitude Thermal overturning cell
- Previously we found apart from the cancellation of Stokes contribution, there’s substantial additional large-scale structures remains in the upper 50m of the ocean
- Within the upper ocean, there’s anomalous extratropical advective heat convergence in all ocean basins, combined with anomalous high-latitude heat divergence; Opposite spatial patterns observed in the deep ocean → indication of the overturning
- The interface between the upper and deep ocean shows coherent vertical heat flux structures → ==further suggesting a broad thermal overturning between extratropical and polar water==
- In the tropical also observes strong intermediate scale heat convection → ==🟢there’s a general latitudinal dependency of the overturning?==
![[Pasted image 20261126110219.png]]


## [[2026-11-24]] Cancellation of direct Stokes heat transport
![[Pasted image 20261126105138.png]]
Figure caption: The total response in depth-integral horizontal advective heat transport convergence and its decomposition to direct Stokes contribution and Eulerian responses. First column is the column-integral; Second and Third column is the top13levels and levels13to71 integrals, respectively. 

**Interpretation**:
- **Compensation of Direct Stokes advective heat transport**
	- Direct Stokes advective heat transport is largely opposed by the induced Eulerian response
	- Approximately 97% of the projected convergence compensation occurs within the effective Stokes layer
	- This compensation is robust across seasons and spatial resolutions
	- However, the cancellation of the direct Stokes pattern does not imply complete cancellation of the total heat transport response
- **3D ocean adjustment to shallow Stokes forcing**
	- The effective Stokes layer Eulerian response contains substantial additional sturctures, including regional compensation overshoot → ==Stokes-induced Eulerian compensation extends well below the effective Stokes layer==
	- The deeper Eulerian response partly compensates that remaining upper-ocean response
	- The Eulerian response exhibits structures across multiple spatial scales.
	- The spatial and vertical structures suggest a broader circulation adjustment beyond local anti-Stokes compensation.

## [[2026-11-17]] Near thermo-equilibrium branching off 30 years
![[Pasted image 20261117102335.png]]
- After running from 1990-2005 (common spin-up), branching to:
	- EXP: `withStokes`
	- CTL: `noStokes` → should be 45 years in total
- The global heat content started to become stable

![[Pasted image 20261117103725.png]]

- There’s a sign change from 2025, as the global mean surface heat flux started to be come positive → ocean taking up heat from the atmosphere, and the `withStokes` simulation takes more than `noStokes` simulation.
- Previously, `withStokes` lose less heat to the atmosphere, now taking more, retaining the global ocean heat content larger than the `noStokes`
- the mean different by calculating the 2005-2035 period find the difference in HeatFlux_total could explain 88% of the mean difference in ocean heat content, by converting the ocean heat content to equivalent heat flux.
## [[2026-11-16]] How to use `noStokes` simulation?
three related diagnostics:
1. **Reference-state departure**
    $$ F_S(t)-\operatorname{clim}(F_N). $$
    This shows how the withStokes state evolves relative to the noStokes climatology at each time step
2. **Mean climatological response**
    $$ \overline F_S-\overline F_N. $$
    This quantifies the finite-period mean difference.
3. **Departure relative to control variability**
    Show the noStokes percentile envelope or standardized departure $Z_S$. $$Z_S(t,\phi) = \frac{ F_S(t,\phi)-\overline{F_N}(\phi) }{ \sigma_{N,\mathrm{residual}}(\phi) }.$$
    This expresses the withStokes departure in units of noStokes variability. Because the control is drifting, $\sigma_{N,\mathrm{residual}}$ should preferably be calculated after removing its seasonal cycle and trend. This is an effect-size diagnostic, not automatically a significance test.

> [!Important] research question is now:
> How does the finite-period mean OHT climatology differ between withStokes and noStokes?

Use the same matched 30 post-branching years for both simulations.
- For the annual-mean response: $$\Delta F_{\mathrm{annual}}(\phi) = \overline{F_{\mathrm{withStokes}}}(\phi) - \overline{F_{\mathrm{noStokes}}}(\phi).$$
	- This produces one latitude profile.
- For the climatological monthly response: $$\Delta F_m(\phi) = \overline{F_{\mathrm{withStokes}}\mid m}(\phi) - \overline{F_{\mathrm{noStokes}}\mid m}(\phi),$$
	- where $m$ is January, February, etc. This produces 12 latitude profiles and describes how the mean seasonal cycle differs.
## [[2026-11-15]] Not thermodynamic equilibrium
![[Pasted image 20261116135006.png]]
When convert the global ocean heat content loss in $J$ to equivalent heat flux $Wm^{-2}$:
```
noStokes
  trend: -6.460e+21 J/year
  power: -204.707 TW
  equivalent flux: -0.5693 W/m²

withStokes
  trend: -5.829e+21 J/year
  power: -184.701 TW
  equivalent flux: -0.5137 W/m²

withStokes − noStokes
  trend: 6.314e+20 J/year
  power: 20.009 TW
  equivalent flux: 0.0556 W/m²
```
- Why reducing? The ocean in general did not reach to a quasi-equilibrium state, with a net energy loss to the ==“atmosphere”, which served as an infinite heat reservoir in our ICON-O simulation==
- The anomaly between `withStokes` to `noStokes` reaches to only $0.05 Wm^{-2}$, which is around 10% compared to the control flux 
This anomaly is well explained by the difference in the total surface heat flux anomaly between two simulations:
![[Pasted image 20261116135233.png]]
By taking the mean over the simulation year:
```
Mean surface flux, noStokes:   -0.2260 W/m²
Mean surface flux, withStokes: -0.1679 W/m²
Surface-flux difference:       0.0582 W/m²

Heat-content tendency difference: 0.0556 W/m²
Differential budget residual:    -0.0026 W/m²
```

- So the difference in the mean surface flux could explain ~95% of the difference in the reduction of the global ocean heat content. 
- the `withStokes` simulation reduces slower in the global ocean heat content, and is reflected mostly in the less negative heat flux (less ocean heat → atmosphere), and is also reflected in smaller global mean SST:
![[Pasted image 20261116135843.png]]
- might be a side story but may not be the main focus of my study, as suggested by Noel #presenter/Noel_Gutierrez-Brizuela , the main focus should be the energy/heat redistribution by the ocean

## [[2026-11-15]] `global_hfbasin` vs `global_hfl` 
The source explicitly describes the final step as calculating heat transport from the residual of heat-content tendency and integrated surface heat flux. See the [ICON-O diagnostic source](https://github.com/wafarm/icon-model/blob/main/src/ocean/diagnostics/mo_ocean_diagnostics.f90) and [ICON-O output documentation](https://icon-o.gitlab-pages.dkrz.de/icon-o-documentation/0306_output.html).

### Definition
Consider the ocean north of latitude $\phi$. Define:
- $H_N(\phi)$: heat content north of $\phi$;
- $Q_N(\phi)$: integrated surface heat flux north of $\phi$, positive into the ocean;
- $F(\phi)$: northward OHT across $\phi$, positive into the northern region.

Its heat budget is
$$ \frac{\partial H_N}{\partial t} = Q_N+F. $$
Therefore,
$$ F(\phi) = \frac{\partial H_N}{\partial t} - Q_N. $$
In the ICON source:
$$ \texttt{global\_hfl}=-Q_N, $$
while the final diagnosed transport is
$$ \boxed{ \texttt{global\_hfbasin} = \texttt{global\_hfl} + \frac{\partial H_N}{\partial t} } $$
with the appropriate ICON sign convention. Internally, ICON stores the tendency contribution with the opposite sign, explaining the source line

```
global_hfbasin = global_hfl - global_hfbasin
```

The storage calculation includes temperature tendency and, at the surface level, ice and snow tendencies. The implementation is visible in the [ICON-O diagnostic source](https://github.com/wafarm/icon-model/blob/main/src/ocean/diagnostics/mo_ocean_diagnostics.f90).

Conceptually,
$$\mathrm{global\_hfbasin} = \mathrm{implied\ transport\ from\ surface\ flux} - \mathrm{storage\ contribution},$$

using ICON’s internal sign convention.

### Summary
> [!Important] 
> - `global_hfl` answers what northward OHT would be required to balance the surface heat-flux pattern if regional ocean heat storage were zero → implied, at equilibrium $\frac{\partial H_N}{\partial t}\approx 0 \rightarrow F\approx \texttt{global\_hfl}$
> - `global_hfbasin` is a budget-consistent transport diagnostic, but it is not a pure direct advective transport diagnostic.

But my simulations are losing heat, so this equilibrium assumption is not satisfied. Surface-flux-implied OHT does not account for the spatial pattern of ocean heat storage, an important limitation in transient climates.

### At global boundary
At the global boundary, At the southernmost latitude, the northern “cap” is the entire ocean. Physical OHT across the pole must be zero:

$$ F(-90^\circ)=0. $$
But raw implied transport gives
$$ \texttt{global\_hfl}(-90^\circ) = -Q_{\mathrm{global}}, $$

which is nonzero whenever the ocean gains or loses heat globally.
For example,
$$ \Delta Q_{\mathrm{global}} \approx 0.0582\ \mathrm{W\,m^{-2}} \approx20.9\ \mathrm{TW}, $$
so the withStokes-minus-noStokes implied transport at the southern endpoint should be approximately
$$ \Delta\texttt{global\_hfl}(-90^\circ) \approx-20.9\ \mathrm{TW}. $$
The differential heat-content tendency is approximately
$$ \Delta\frac{dH}{dt} \approx+20.0\ \mathrm{TW}. $$
Therefore,
$$ \Delta\texttt{global\_hfbasin}(-90^\circ) \approx 20.0-20.9 = -0.9\ \mathrm{TW}. $$
That is precisely your differential budget residual. So `global_hfbasin` already uses the storage tendency to cancel almost all of the global surface-flux imbalance.
Using `global_hfl` alone would not cancel the `HeatFlux_Total_global` difference—it would explicitly retain it.

> [!Question] Which one to use?
> - If your question is: **How does actual heat redistribution differ between the two transient simulations**?
> 	- then use $$\Delta\overline{\texttt{global\_hfbasin}}.$$
> 	- It represents the budget-inferred OHT after accounting for regional storage.
> - If your question is: **What redistribution would be required to balance the surface-flux anomaly if storage were negligible?**
> 	- then use $$\Delta\overline{\texttt{global\_hfl}}.$$
>
### Three-part decomposition
```python

d_hf = (
    qps_ww["global_hfbasin"].mean("time")
    - qps_nw["global_hfbasin"].mean("time")
)

d_hfl = (
    qps_ww["global_hfl"].mean("time")
    - qps_nw["global_hfl"].mean("time")
)

# Physical cumulative heat-storage contribution north of each latitude
d_storage = d_hf - d_hfl
```
Then calculate the convergence from each:
```python
Q_total = ioht_convergence_from_area_band(
    d_hf.squeeze(drop=True), area_band
)

Q_implied = ioht_convergence_from_area_band(
    d_hfl.squeeze(drop=True), area_band
)

Q_storage = Q_total - Q_implied

```
The physical meanings:
- $Q_{\text{total}} = \Delta C_{\text{OHT}}$
- $Q_{\text{implied}} = -\Delta Q_{\text{surf}}$
- $Q_{\text{storage}} = \Delta \frac{\partial H}{\partial t}$
and: $$\Delta C_{\text{OHT}}=\Delta \frac{\partial H}{\partial t} - \Delta Q_{\text{surf}}$$
This decomposition can tell you whether a convergence anomaly primarily:
- changes regional heat storage;
- balances a surface-flux anomaly;
- or involves both.

### Direct heat transport
Conceptually,
$$ F_{\mathrm{direct}}(\phi) = \rho_0c_p \int_{\text{section at }\phi} v_n\,\theta\,dA $$
represents heat actually crossing the latitude section. Meanwhile,
$$ F_{\mathrm{hfbasin}} = \frac{\partial H_N}{\partial t}-Q_N $$
is the same transport inferred from the heat budget of the ocean north of that latitude. If every budget term is represented consistently,
$$ F_{\mathrm{direct,total}} \approx F_{\mathrm{hfbasin}}. $$
but this usually represents resolved advective heat transport. The budget-derived `global_hfbasin` can include the effective contribution of every process affecting the heat budget:
$$F_{\mathrm{hfbasin}} \approx F_{\mathrm{resolved\ advection}} + F_{\mathrm{parameterized}} + F_{\mathrm{diffusive}} + F_{\mathrm{ice/snow}} + F_{\mathrm{numerical\ residual}}.$$
The useful diagnostic comparison would be
$$F_{\mathrm{hfbasin}}-F_{\mathrm{direct,advective}}.$$
This residual measures the combined contribution from parameterized mixing, diffusion, ice-related terms, sampling limitations and numerical budget errors. So yes: direct transport is the appropriate independent comparison for `global_hfbasin`; `global_hfl` is instead a complementary surface-budget diagnostic.

## [[2026-08-31]] Some thoughts
For the simulations, I would think in three layers:
1. **Immediate / transient adjustment**  
    After Stokes forcing is introduced, the ocean will first adjust through fast processes: velocity changes, pressure-gradient response, vertical motion, and near-surface compensation. This is worth analysing because my forcing is hourly and seasonally varying, so the transient response is part of the physical problem, not just noise.
2. **Seasonal adjusted response**  
    This is probably my main target. After removing the initial spin-up, compare monthly/seasonal means between CTRL and STOKES. The question becomes: does the Stokes-forced experiment show a coherent residual response organised by wave regimes, swell seasonality, latitude bands, or basins?
3. **Longer-term mean imprint**  
    I would avoid calling this “quasi-equilibrium” unless the simulation is very long. The ocean, especially below the mixed layer, may not equilibrate on my integration length. A safer phrase is **“adjusted climatological response”** or **“multi-year mean residual imprint.”**
    
For “non-negligible,” I would define it later using three criteria rather than one number:
- **Detectable**: STOKES minus CTRL exceeds internal variability or remains robust across months/seasons/years.
- **Dynamically organised**: the response is spatially coherent and linked to Stokes transport convergence/divergence, swell regimes, rotation, stratification, or basin geometry.
- **Tracer-relevant**: the circulation response changes heat/salt/tracer transport, especially where compensation occurs at depths with different tracer properties.
# Detailed output
## Summary Table

| EXP ID | Forcing | Period | Description |
| ------ | ------- | ------ | ----------- |
|        |         |        |             |

## Description
- **Parent run** 
	- ICON-O, r2b7, L72
	- ERA5 Stewart single-year-repeat forcing (1990/1991)
	- 15 years of spin up; model year 1990-01 to 2015-01
- **Branches**: restart from the Parent simulation
	- noStokes: continued simulation without Stokes forcings, but with detailed output
	- withStokes: 
		- enable Stokes forcing and Apply velocity diffusion on Eulerian velocity
		- in the first month, enable the `l_restart_from_eulerian = .TRUE.`, then continue with normal Stokes restart
## Output
- Parent run: minimum output with only `_P1M_qps` and `_P1M_mon`
- Branches:
	- **Common**:
		- monthly means of 3D scalar: `to, so`
		- monthly means of 3D velocity: `u,v,w,uu,vv`
			- `uu,vv` used for EKE calculation: $EKE = \frac{(<u^2>-<u>^2+<v^2>-<v>^2)}{2}$
		- monthly means of surface 2D fields: `tos, sos, zos, zos_square, mlotst, mld, HeatFlux_Total, HeatFlux_Shortwave, HeatFlux_LongWave, HeatFlux_LongWave, HeatFlux_Sensible, HeatFlux_Latent`
		- monthly means of vertical mixing: `tke, tke_Lmix, tke_Ttot, tke_Tbck, tke_Tiwf, tke_Twin, tke_Tdis, tke_Tdif, tke_Tspr, tke_Tbpr, tke_Pr, tke_plc` 
		- monthly means of freshwater/heat transport per basin: `global_hfbasin, atlantic_hfbasin, pacific_hfbasin, global_sltbasin, atlantic_sltbasin, pacific_sltbasin`
		- monthly means of tracer flux: `uT, vT, wT, uS, vS, wS`
		- monthly eddy density fluxes: `rho, uR, vR, wR` 
		- monthly mean stresses:
			- ERA5 stress received by ICON: `era5_ustress/vstress`.
			- Intermediate open-water atmospheric stress: `atmos_fluxes_stress_xw/yw`.
			- Final stress actually applied to the ocean: `TopBC_SurfStress_u/v`.
			- `tauxu` and `tauyv` are then stress–velocity products derived from the final applied stress.
	- withStokes additional
		- monthly means of velocity + `stokes_u, stokes_v, eulerian_u, eulerian_v`
		- monthly means of tracer flux + `eulerian_uT, eulerian_vT, stokes_uT, stokes_vT`, same as salt flux

