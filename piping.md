# Module heat\_transfer.piping

Utilities for hydraulics calculations.

Contains functions for hydrodynamic calculations. The main source of the
equations is Crane TP-410.

## Functions

  - `Cv_to_K(Cv, ID)`  
    Calculate resistance coefficient K based on flow coefficient value
    Cv. Based on definition: Cv = Q*sqrt(rho/(d\_P*rho\_w)) where Q -
    volumetric flow, rho - flow density rho\_w - water density at 60 F
    d\_P - pressure drop through the valve. \[Cv\] =
    gal/(min\*(psi)\*\*0.5)
  - `K_to_Cv(K, ID)`  
    Calculate flow coefficient Cv based on resistance coefficient value
    K. Based on definition: Cv = Q*sqrt(rho/(d\_P*rho\_w)) where Q -
    volumetric flow, rho - flow density rho\_w - water density at 60 F
    d\_P - pressure drop through the valve. \[Cv\] =
    gal/(min\*(psi)\*\*0.5)
  - `PRV_flow(ID, Kd, Fluid)`  
    Calculate mass flow through the relief valve based on BPVC VIII div.
    1 UG-131 (e) (2).
  - `beta(d1, d2)`  
    Calculate beta = d/D for contraction or enlargement.
  - `dP_darcy(K, rho, w)`  
    Darcy equation for pressure drop. K - resistance coefficient rho -
    density of flow at entrance w - flow speed
  - `equivalent_orifice(m_dot, dP,
    Fluid=<heat_transfer.cp_wrapper.ThermState object>)`  
    Calculate ID for the equivalent square edge orifice (Cd = 0.61) for
    given flow and pressure drop.
  - `half_width(d_1, T_b, T_h, c, D_h)`  
    Calculate ‘half width’ of reinforcement zone per B31.3 304.3.3.
  - `to_mass_flow(Q_std, Fluid=<heat_transfer.cp_wrapper.ThermState
    object>)`  
    Calculate mass flow for given volumetric flow at standard
    conditions.
  - `to_standard_flow(flow_rate, Fluid)`  
    Converting volumetric flow at certain conditions or mass flow to
    flow at NTP.

## Classes

  - `AbstractElbow(R_D, N, angle)`  
    Abstract Elbow class. **init** method is abstract to avoid
    instantiation of this class. method K defines flow resistance
    calculation. R\_D: elbow radius/diameter ratio N: number of elbows
    in the pipeline (to be used with lumped Darcy equation)
    
    ### Ancestors (in MRO)
    
      - abc.ABC
    
    ### Descendants
    
      - heat\_transfer.piping.PipeElbow
      - heat\_transfer.piping.TubeElbow
    
    ### Instance variables
    
      - `K`  
        Pressure drop in an elbow fitting. Based on Handbook of
        Hydraulic Resistance by I.E. Idelchik.

  - `AbstractTee(direction)`  
    Abstract Tee class. **init** method is abstract to avoid
    instantiation of this class. method K defines flow resistance
    calculation.
    
    ### Ancestors (in MRO)
    
      - abc.ABC
    
    ### Descendants
    
      - heat\_transfer.piping.PipeTee
      - heat\_transfer.piping.TubeTee
    
    ### Instance variables
    
    `K` :

  - `Conic_Orifice(D, ID)`  
    Conic orifice
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Orifice
      - heat\_transfer.piping.Pipe

  - `Contraction(Pipe1, Pipe2, theta=<Quantity(180, 'degree')>)`  
    Sudden and gradual contraction based on Crane TP-410.
    
    Pipe1: upstream pipe Pipe2: downstream pipe theta: contraction angle
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Corrugated_Pipe(D, L=<Quantity(0, 'meter')>)`  
    Corrugated pipe class.
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Enlargement(Pipe1, Pipe2, theta=<Quantity(180, 'degree')>)`  
    Sudden and gradual enlargement based on Crane TP-410.
    
    Pipe1: upstream pipe Pipe2: downstream pipe theta: contraction angle
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Entrance(ID)`  
    Pipe entrance, flush, sharp edged.
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Exit(ID)`  
    Pipe exit, projecting or sharp-edged, or rounded.
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Globe_valve(D)`  
    Globe valve.
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Orifice(ID)`  
    Square-edged orifice plate
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe
    
    ### Descendants
    
      - heat\_transfer.piping.Conic\_Orifice

  - `ParallelPlateRelief(Springs, Plate, Supply_pipe)`  
    Initiate Parallel Plate instance.
    
    Springs: dictionary containing ‘N’ - number of springs, ‘k’ - spring
    rate, and ‘dx\_precomp’ - pre-compression length Plate: dictionary
    containing ‘OD\_plate’ - OD of the plate, ‘OD\_O\_ring’ - OD of the
    O-Ring installed, and ‘W\_plate’ - plate weight Supply\_pipe:
    Pipe/Tube object of upstream pipe
    
    ### Methods
    
      - `P_open(self)`  
        Calculate pressure required to fully open Parallel Plate relief
      - `P_set(self)`  
        " Calculate set (lift) pressure of the Parallel Plate relief

  - `Pipe(D_nom, SCH=40, L=<Quantity(0, 'meter')>, c=<Quantity(0,
    'millimeter')>)`  
    NPS pipe class.
    
    Pipe objects represent actual parts of the pipeline. The Pipe object
    will contain information such as OD, ID, wall thickness, and can be
    used to calculate flow coefficient K that is used for flow
    calculations.
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Descendants
    
      - heat\_transfer.piping.VJ\_Pipe
      - heat\_transfer.piping.Corrugated\_Pipe
      - heat\_transfer.piping.Entrance
      - heat\_transfer.piping.Exit
      - heat\_transfer.piping.Orifice
      - heat\_transfer.piping.Tube
      - heat\_transfer.piping.PipeElbow
      - heat\_transfer.piping.PipeTee
      - heat\_transfer.piping.Valve
      - heat\_transfer.piping.Globe\_valve
      - heat\_transfer.piping.V\_Cone
      - heat\_transfer.piping.Contraction
      - heat\_transfer.piping.Enlargement
    
    ### Instance variables
    
      - `ID`  
        :obj:`pint.Quantity` {length: 1}: ID of the Pipe based on NPS
        table.
      - `K`  
        :obj:`pint.Quantity` {length: 1}: Resistance coefficient.
      - `OD`  
        :obj:`pint.Quantity` {length: 1}: Pipe OD based on NPS table.
      - `area`  
        :obj:`pint.Quantity` {length: 2}: Cross sectional area of pipe.
      - `volume`  
        :obj:`pint.Quantity` {length: 3}: Pipe inner volume.
      - `wall`  
        :obj:`pint.Quantity` {length: 1}: Wall thickness of Pipe based
        on NPS table.
    
    ### Methods
    
      - `branch_reinforcement(self, BranchPipe, P, beta=<Quantity(90,
        'degree')>, d_1=None, T_r=<Quantity(0, 'inch')>)`  
        Calculate branch reinforcement status for given BranchPipe and
        reinforcing ring thickness, Tr.
        
        #### Parameters:
        
          - BranchPipe (:obj:`Pipe`)  
            Branch pipe/tube instance with S, E, W, Y properties defined
          - P (:obj:`pint.Quantity` {length: -1, mass: 1, time: -2})  
            Design pressure
          - beta (:obj:`pint.Quantity` {dimensionless})  
            Smaller angle between axes of branch and run d\_1
            (:obj:`pint.Quantity` {length: 1})
            Effective length removed from pipe at branch (opening for
            branch)
          - T\_r (:obj:`pint.Quantity` {length: 1})  
            Minimum thickness of reinforcing ring
    
      - `check_material_defined(self)`  
        Check whether following properties S, E, W, Y for stress
        calculations are defined.
        
          - S: Stress value for pipe material
          - E: Quality factor from Table A-1A or A-1B
          - W: Weld joint strength reduction factor in accordance with
            302.3.5 (e)
          - Y: coefficient from Table 304.1.1
    
      - `f_T(self)`  
        Calculate Darcy friction factor for complete turbulence for
        clean steel pipe.
        
        Fitted logarithmic function to data from A-25.
        
        ## Returns
        
        :obj:`pint.Quantity` {dimensionless} Darcy friction factor.
    
      - `pressure_design_thick(self, P_int, P_ext=<Quantity(0,
        'pound_force_per_square_inch_gauge')>)`  
        Calculate pressure design thickness for given pressure and pipe
        material.
        
        Based on B31.3 304.1.
        
        ## Parameters
        
        P\_int : obj:`pint.Quantity` {length: -1, mass: 1, time: -2}
        Internal pressure, absolute P\_ext : obj:`pint.Quantity`
        {length: -1, mass: 1, time: -2} External pressure, absolute
        
        ## Returns
        
        :obj:`pint.Quantity` {length: 1} Minimum required wall
        thickness.
    
      - `update(self, **kwargs)`  
        Add attributes, e.g. material stress or weld joint strength to
        the pipe.
        
        ## Parameters
        
        \*\*kwargs Parameters of the pipe, e.g. S=Q\_(‘16700 psi’),
        Y=0.4.

  - `PipeElbow(D_nom, SCH=40, R_D=1.5, N=1, angle=<Quantity(90,
    'degree')>)`  
    NPS Tee fitting.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.AbstractElbow
      - abc.ABC
      - heat\_transfer.piping.Pipe

  - `PipeTee(D_nom, SCH=40, direction='thru')`  
    NPS Tee fitting.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.AbstractTee
      - abc.ABC
      - heat\_transfer.piping.Pipe

  - `Piping(Fluid, Pipes=[])`  
    Piping system defined by initial conditions and structure of pipe
    elements. Piping is modeled as a list of Pipe objects with given
    conditions at the beginning. Implemented methods allow to calculate
    pressure drop for given mass flow rate or mass flow rate for given
    pressure drop using lumped Darcy equation. All flow coefficients K
    are converted to the same base and added together to calculate
    single K value for the whole piping. This K value is used with Darcy
    equation to calculate pressure drop or mass flow.
    
    ### Ancestors (in MRO)
    
      - builtins.list
    
    ### Instance variables
    
    `volume` :
    
    ### Methods
    
      - `K(self)`  
        Converting and adding flow coefficients K to same area.
    
      - `P_in(self, m_dot, P_out=<Quantity(0,
        'pound_force_per_square_inch_gauge')>, P_min=<Quantity(0,
        'pound_force_per_square_inch_gauge')>, P_max=<Quantity(200,
        'bar')>)`  
        Calculate upstream pressure given mass flow and downstream
        pressure.
        
        :m\_dot: mass flow :P\_out: downstream pressure :P\_min: min
        expected pressure; should be lower than actual value :P\_max:
        max expected pressure; should be higher than actual value
    
    `add(self, *Pipes)` :
    
      - `dP(self, m_dot)`  
        Calculate pressure drop through piping. Lumped method using
        Darcy equation is used. The pressure dropped is checked for
        choked condition.
      - `m_dot(self, P_out=<Quantity(0,
        'pound_force_per_square_inch_gauge')>)`  
        Calculate mass flow through the piping using initial conditions
        at the beginning of piping. Simple solution using Darcy equation
        is used.

  - `Tube(OD, wall=<Quantity(0, 'meter')>, L=<Quantity(0, 'meter')>,
    c=<Quantity(0, 'meter')>)`  
    Tube, requires OD and wall thickness specified
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe
    
    ### Descendants
    
      - heat\_transfer.piping.TubeElbow
      - heat\_transfer.piping.TubeTee

  - `TubeElbow(OD, wall, R_D=1.5, N=1, angle=<Quantity(90,
    'degree')>)`  
    NPS Tee fitting.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.AbstractElbow
      - abc.ABC
      - heat\_transfer.piping.Tube
      - heat\_transfer.piping.Pipe

  - `TubeTee(OD, wall, direction='thru')`  
    Tee fitting based.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.AbstractTee
      - abc.ABC
      - heat\_transfer.piping.Tube
      - heat\_transfer.piping.Pipe

  - `VJ_Pipe(D_nom, SCH, L, VJ_D, VJ_SCH=5)`  
    Vacuum jacketed pipe.
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `V_Cone(D, beta, Cf, SCH=40)`  
    McCrometer V-Cone flowmeter.
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Valve(ID, Cv)`  
    Generic valve with known Cv.
    
    Generate Pipe object.
    
    ## Parameters
    
    D\_nom : int or :obj:`Quantity` Nominal diameter of piping; can be
    dimensionless or having a unit of length. SCH : int Pipe schedule.
    Default value is SCH 40 (STD). L : :obj:`Quantity` Pipe length c :
    :obj:`Quantity` Sum of the mechanical allowances plus corrosion and
    erosion allowances. Should have unit of length.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe
