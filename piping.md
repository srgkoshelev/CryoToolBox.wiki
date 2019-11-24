# Module heat\_transfer.piping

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

  - `Conic_Orifice(D, ID)`  
    Conic orifice
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Orifice
      - heat\_transfer.piping.Pipe

  - `Contraction(ID1, ID2, theta=<Quantity(180, 'degree')>)`  
    Sudden and gradual contraction based on Crane TP-410.
    
    ID1: upstream pipe ID ID2: downstream pipe ID theta: contraction
    angle
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Corrugated_Pipe(D, L=<Quantity(0, 'meter')>)`  
    Corrugated pipe class.
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Elbow(D_nom, SCH=40, R_D=1.5, N=1, angle=<Quantity(90,
    'degree')>)`  
    NPS elbow. R\_D: elbow radius/diameter ratio N: number of elbows in
    the pipeline (to be used with lumped Darcy equation)
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe
    
    ### Instance variables
    
      - `K`  
        Pressure drop in an elbow fitting. Based on Handbook of
        Hydraulic Resistance by I.E. Idelchik.

  - `Enlargement(ID1, ID2, theta=<Quantity(180, 'degree')>)`  
    Sudden and gradual enlargement based on Crane TP-410.
    
    ID1: upstream pipe ID ID2: downstream pipe ID theta: contraction
    angle
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Entrance(ID)`  
    Pipe entrance, flush, sharp edged.
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Exit(ID)`  
    Pipe exit, projecting or sharp-edged, or rounded.
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Globe_valve(D)`  
    Globe valve.
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Orifice(ID)`  
    Square-edged orifice plate
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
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
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Descendants
    
      - heat\_transfer.piping.VJ\_Pipe
      - heat\_transfer.piping.Corrugated\_Pipe
      - heat\_transfer.piping.Entrance
      - heat\_transfer.piping.Exit
      - heat\_transfer.piping.Orifice
      - heat\_transfer.piping.Tube
      - heat\_transfer.piping.Elbow
      - heat\_transfer.piping.PipeTee
      - heat\_transfer.piping.Valve
      - heat\_transfer.piping.Globe\_valve
      - heat\_transfer.piping.V\_Cone
      - heat\_transfer.piping.Contraction
      - heat\_transfer.piping.Enlargement
    
    ### Instance variables
    
      - `Area`  
        Calculate cross sectional area of pipe.
        
        :returns: pipe cross section area
    
      - `ID`  
        Return ID of the Pipe based on NPS table.
        
        :returns: pipe ID in unit of length
    
      - `K`  
        Calculate resistance coefficient for the Pipe element.
        
        :returns: resistance coefficient
    
      - `OD`  
        Return OD of the Pipe based on NPS table.
        
        :returns: pipe OD in unit of length
    
      - `wall`  
        Return wall thickness of Pipe based on NPS table.
        
        :returns: pipe wall in unit of length
    
    ### Methods
    
      - `branch_reinforcement(self, BranchPipe, P, beta=<Quantity(90,
        'degree')>, d_1=None, T_r=<Quantity(0, 'inch')>)`  
        Calculate branch reinforcement status for given BranchPipe and
        reinforcing ring thickness, Tr. :BranchPipe: Branch pipe/tube
        instance with S, E, W, Y properties defined :P: Design pressure
        :beta: Smaller angle between axes of branch and run :d\_1:
        Effective length removed from pipe at branch (opening for
        branch) :T\_r: Minimum thickness of reinforcing ring
    
      - `check_material_defined(self)`  
        Check whether instance has following material properties
        defined: :S: Stress value for pipe material :E: Quality factor
        from Table A-1A or A-1B :W: Weld joint strength reduction factor
        in accordance with 302.3.5 (e) :Y: coefficient from Table
        304.1.1
    
      - `f_T(self)`  
        Calculate Darcy friction factor for complete turbulence for
        clean steel pipe. Fitted logarithmic function to data from A-25.
        
        :returns: Darcy friction factor
    
      - `pressure_design_thick(self, P_int, P_ext=<Quantity(0,
        'pound_force_per_square_inch_gauge')>)`  
        Calculate pressure design thickness for given pressure and pipe
        material. Based on B31.3 304.1. :P: internal design pressure,
        gauge
    
      - `update(self, **kwargs)`  
        Add attributes, e.g. material stress or weld joint strength to
        the pipe.

  - `PipeTee(D_nom, SCH=40, direction='thru')`  
    NPS Tee fitting.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Tee
      - abc.ABC
      - heat\_transfer.piping.Pipe

  - `Piping(Fluid, Pipes=[])`  
    Piping system defined by initial conditions and structure of pipe
    elements.
    
    ### Ancestors (in MRO)
    
      - builtins.list
    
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

  - `Tee(direction)`  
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

  - `Tube(OD, wall=<Quantity(0, 'meter')>, L=<Quantity(0, 'meter')>,
    c=<Quantity(0, 'meter')>)`  
    Tube, requires OD and wall thickness specified
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe
    
    ### Descendants
    
      - heat\_transfer.piping.TubeTee

  - `TubeTee(OD, wall, direction='thru')`  
    Tee fitting based.
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Tee
      - abc.ABC
      - heat\_transfer.piping.Tube
      - heat\_transfer.piping.Pipe

  - `VJ_Pipe(D_nom, SCH, L, VJ_D, VJ_SCH=5)`  
    Vacuum jacketed pipe.
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `V_Cone(D, beta, Cf, SCH=40)`  
    McCrometer V-Cone flowmeter.
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe

  - `Valve(ID, Cv)`  
    Generic valve with known Cv.
    
    Initiate instance of the Pipe class.
    
    :D\_nom: nominal diameter of piping; can be dimensionless or having
    a unit :SCH: pip schedule :L: pipe length :c: sum of the mechanical
    allowances plus corrosion and erosion allowances :returns: None
    
    ### Ancestors (in MRO)
    
      - heat\_transfer.piping.Pipe
