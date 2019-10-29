Help on module heat_transfer.functions in heat_transfer:

NAME
    heat_transfer.functions

FUNCTIONS
    Bi(k, L_c, h)
        Calculate Biot number for a solid.
        
        :k: thermal conductivity of the solid
        :L_c: characteristic length; L_c = V/A_s, where
            :V: volume of the solid
            :A_s: surface area of the solid
        :h: heat transfer coefficient
        :returns: Biot number, dimensionless
    
    C1_cyl(Bi)
        Calculate first term C1 coefficient for infinite cylinder.
        
        :Bi: Biot number
        :returns: C1 for infinite cylinder
    
    Fo_cyl(theta, Bi)
        Calculate Fourier number for infinite cylinder using approximate solution.
        Approximate solution is applicable when the solid has uniform temperature.
        
        :theta: dimensionless temperature difference
        :Bi: Biot number
        :returns: Fourier number, dimensionless
    
    Gr(Fluid, T_surf, L_surf)
        Calculate Grashof number.
        
        :Fluid: ThermState object describing thermodynamic state (fluid, T, P)
        :T_surf: surface temperature
        :L_surf: characteristic length
        :returns: Grashof number, dimensionless
    
    Nu_cyl_hor(Fluid, T_cyl, D_cyl)
        Calculate Nusselt number for vertical cylinder.
        Only natural convection currently supported.
        
        :Fluid: ThermState object describing thermodynamic state (fluid, T, P)
        :T_cyl: surface temperature
        :D_cyl: cylinder diameter
        :returns: Nusselt number, dimensionless
    
    Nu_cyl_vert(Fluid, T_cyl, D_cyl, L_cyl)
        Calculate Nusselt number for vertical cylinder.
        Only natural convection currently supported.
        
        :Fluid: ThermState object describing thermodynamic state (fluid, T, P)
        :T_cyl: surface temperature
        :D_cyl: cylinder diameter
        :L_cyl: cylinder length
        :returns: Nusselt number, dimensionless
    
    Pr(Fluid)
        Calculate Prandtl number.
        
        :Fluid: ThermState object describing thermodynamic state (fluid, T, P)
        :returns: Prandtl number, dimensionless
    
    Ra(Fluid, T_surf, L_surf)
        Calculate Rayleigh number.
        
        :Fluid: ThermState object describing thermodynamic state (fluid, T, P)
        :T_surf: surface temperature
        :L_surf: characteristic length
        :returns: Rayleigh number, dimensionless
    
    Re(Fluid, m_dot, D)
        Calculate Reynolds number.
        
        :Fluid: ThermState object describing thermodynamic state (fluid, T, P)
        :m_dot: mass flow
        :D: characteristic length/hydraulic diameter
        :returns: Reynolds number, dimensionless
    
    alpha(k, rho, C)
        Calculate thermal diffusivity.
        
        :k: thermal conductivity of the solid
        :rho: density of the solid
        :C: specific heat capacity
        :returns: thermal diffusivity
    
    from_scfma(Q_air, Fluid)
        Convert volumetric air flow rate into equivalent mass flow of specified fluid.
        Flow through a relief device with invariant Area/discharge coefficient (KA).
        Invert function to to_scfma().
        
        :Q_air: volumetric air flow rate
        :Fluid: thermodynamic state ThermState instance
        :returns: mass flow rate
    
    heat_trans_coef(Fluid, Nu, L_surf)
        Calculate heat transfer coefficient.
        
        :Fluid: ThermState object describing thermodynamic state (fluid, T, P)
        :Nu: Nusselt number
        :L_surf: characteristic length:
            :Horizontal cylinder: L_surf = D_cyl
            :Vertical cylinder: L_surf = L_cyl
        :returns: heat transfer coefficient
    
    log(...)
        log(x, [base=math.e])
        Return the logarithm of x to the given base.
        
        If the base not specified, returns the natural logarithm (base e) of x.
    
    log10(x, /)
        Return the base 10 logarithm of x.
    
    nist_curve_fit(T, NIST_coefs)
        Calculate specific heat capacity using NIST properties database.
        https://trc.nist.gov/cryogenics/materials/materialproperties.htm
        
        :T: temperature, K
        :NIST_coefs: coefficients from NIST cryo properties database
        :returns: specific heat capacity
    
    nist_spec_heat(T, material='304ss')
        Calculate specific heat capacity using NIST properties database.
        https://trc.nist.gov/cryogenics/materials/materialproperties.htm
        
        :T: temperature
        :NIST_coefs: coefficients from NIST cryo properties database
        :returns: specific heat capacity
    
    rad_hl(eps_cold=0.55, eps_hot=0.55, T_hot=<Quantity(300, 'kelvin')>, T_cold=<Quantity(77, 'kelvin')>, F1_2=1, eps_baffle=0.02, N_baffles=5)
        Calculate radiative heat load including reduction due to baffles.
        Based on Kaganer "Thermal insulation in cryogenic engineering", p. 42.
        
        :eps_cold: emissivity of the cold surface
        :eps_hot: emissivity of the hot surface
        :T_hot: temperature of the hot surface
        :T_cold: temperature of the cold surface
        :F1_2: F1_2 = F_cold/F_hot
        :eps_baffle: emissivity of the baffle, assumed to be same on both sides
        :N_baffles: number of baffles
        :returns: dict:
                :q0: heat load without any baffles
                :q_baffle: heat load with the baffles
                :eta: effectiveness of the baffles
    
    theta_heat(Fluid, step=0.01)
        Calculate latent heat/specific heat input and temperature for flow capacity calculation per CGA S-1.3 2008 6.1.3.
        :Fluid: ThermState object describing thermodynamic state (fluid, T, P)
        :step: temperature step
        :returns: tuple (specific heat, temperature)
    
    theta_temp(T, T_i, T_inf)
        Calculate dimensionless temperature difference. Used for transient conduction and convection.
        
        :T: variable temperature of the solid
        :T_i: initially uniform temperature of the solid
        :T_inf: temperature of the medium
        :returns: temperature difference, dimensionless
    
    to_scfma(M_dot_fluid, Fluid)
        Convert mass flow rate into equivalent flow of air.
        Flow through a relief device with invariant Area/discharge coefficient (KA).
        
        :M_dot_fluid: mass flow rate
        :Fluid: thermodynamic state ThermState instance
        :returns: volumetric air flow rate
    
    zeta1_cyl(Bi)
        Calculate first term zeta1 coefficient for infinite cylinder.
        
        :Bi: Biot number
        :returns: zeta1 for infinite cylinder

DATA
    Air = <heat_transfer.cp_wrapper.ThermState object>
    CP_const_unit = {'Cpmass': (37, <Unit('joule / kelvin / kilogram')>), ...
    CP_inputs = {'DmassHmass': 30, 'DmassP': 18, 'DmassQ': 8, 'DmassSmass'...
    P_NTP = <Quantity(14.7, 'pound_force_per_square_inch')>
    T_NTP = <Quantity(68, 'degF')>
    logger = <Logger heat_transfer (DEBUG)>
    pi = 3.141592653589793
    ureg = <pint.registry.UnitRegistry object>

FILE
    /Users/skoshelev/repo/heat_transfer/functions.py


