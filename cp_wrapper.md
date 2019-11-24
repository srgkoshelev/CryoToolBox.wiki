# Module heat*transfer.cp*wrapper

## Classes

`ThermState(fluid, backend='HEOS')` : Available backends: HEOS
(opensource), REFPROP. See http://www.coolprop.org/coolprop/REFPROP.html
for details.

    ### Instance variables
    
    `C_gas_constant`
    :   Constant for gas or vapor which is the function of the ratio of
        specific heats k = Cp/Cv. ASME VIII.1-2015 pp. 423-424.
    
    `Cpmass`
    :
    
    `Cpmolar`
    :
    
    `Cvmass`
    :
    
    `Cvmolar`
    :
    
    `Dmass`
    :
    
    `Dmass_critical`
    :
    
    `Dmolar`
    :
    
    `Dmolar_critical`
    :
    
    `Hmass`
    :
    
    `Hmolar`
    :
    
    `MZT`
    :   Calculate sqrt(M/(ZT)) a commonly used square root group for discharge flow calculation.
    
    `P`
    :
    
    `P_critical`
    :
    
    `P_max`
    :
    
    `P_reducing`
    :
    
    `P_triple`
    :
    
    `Prandtl`
    :
    
    `Q`
    :
    
    `Smass`
    :
    
    `Smolar`
    :
    
    `T`
    :
    
    `T_critical`
    :
    
    `T_max`
    :
    
    `T_min`
    :
    
    `T_reducing`
    :
    
    `T_triple`
    :
    
    `backend`
    :   Return backend name
    
    `compressibility_factor`
    :
    
    `conductivity`
    :
    
    `gamma`
    :   Calculate gamma (k) coefficient.
        
        :returns: gamma = k = Cp/Cv
    
    `gas_constant`
    :
    
    `isentropic_expansion_coefficient`
    :
    
    `isobaric_expansion_coefficient`
    :
    
    `isothermal_compressibility`
    :
    
    `molar_mass`
    :
    
    `name`
    :   Return fluid name (backend dependent)
    
    `specific_heat_input`
    :   Calculate Specific heat input, v * (dh/dv)|p.
        This function is not described in AbstractState class.
    
    `viscosity`
    :
    
    ### Methods
    
    `first_partial_deriv(self, Of, Wrt, Constant)`
    :
    
    `update(self, input_name1, input_value1, input_name2, input_value2)`
    :
