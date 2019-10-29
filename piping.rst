Help on module heat_transfer.piping in heat_transfer:

NAME
    heat_transfer.piping

DESCRIPTION
    #' % Utilities for hydraulics calculations
    #' % by Sergey Koshelev

CLASSES
    abc.ABC(builtins.object)
        Tee
            PipeTee(Tee, Pipe)
            TubeTee(Tee, Tube)
    builtins.list(builtins.object)
        Piping
    builtins.object
        ParallelPlateRelief
        Pipe
            Contraction
            Corrugated_Pipe
            Elbow
            Enlargement
            Entrance
            Exit
            Globe_valve
            Orifice
                Conic_Orifice
            Tube
            VJ_Pipe
            V_Cone
            Valve
    
    class Conic_Orifice(Orifice)
     |  Conic_Orifice(D, ID)
     |  
     |  Conic orifice
     |  
     |  Method resolution order:
     |      Conic_Orifice
     |      Orifice
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, D, ID)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Orifice:
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Contraction(Pipe)
     |  Contraction(ID1, ID2, theta=<Quantity(180, 'degree')>)
     |  
     |  Sudden and gradual contraction based on Crane TP-410.
     |  
     |  Method resolution order:
     |      Contraction
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, ID1, ID2, theta=<Quantity(180, 'degree')>)
     |      ID1: upstream pipe ID
     |      ID2: downstream pipe ID
     |      theta: contraction angle
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Corrugated_Pipe(Pipe)
     |  Corrugated_Pipe(D, L=<Quantity(0, 'meter')>)
     |  
     |  Corrugated pipe class.
     |  
     |  Method resolution order:
     |      Corrugated_Pipe
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, D, L=<Quantity(0, 'meter')>)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Elbow(Pipe)
     |  Elbow(D_nom, SCH=40, R_D=1.5, N=1, angle=<Quantity(90, 'degree')>)
     |  
     |  NPS elbow.
     |  R_D: elbow radius/diameter ratio
     |  N: number of elbows in the pipeline (to be used with lumped Darcy equation)
     |  
     |  Method resolution order:
     |      Elbow
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, D_nom, SCH=40, R_D=1.5, N=1, angle=<Quantity(90, 'degree')>)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  K
     |      Pressure drop in an elbow fitting. 
     |      Based on Handbook of Hydraulic Resistance by I.E. Idelchik.
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Enlargement(Pipe)
     |  Enlargement(ID1, ID2, theta=<Quantity(180, 'degree')>)
     |  
     |  Sudden and gradual enlargement based on Crane TP-410.
     |  
     |  Method resolution order:
     |      Enlargement
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, ID1, ID2, theta=<Quantity(180, 'degree')>)
     |      ID1: upstream pipe ID
     |      ID2: downstream pipe ID
     |      theta: contraction angle
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Entrance(Pipe)
     |  Entrance(ID)
     |  
     |  Pipe entrance, flush, sharp edged.
     |  
     |  Method resolution order:
     |      Entrance
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, ID)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Exit(Pipe)
     |  Exit(ID)
     |  
     |  Pipe exit, projecting or sharp-edged, or rounded.
     |  
     |  Method resolution order:
     |      Exit
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, ID)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Globe_valve(Pipe)
     |  Globe_valve(D)
     |  
     |  Globe valve.
     |  
     |  Method resolution order:
     |      Globe_valve
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, D)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Orifice(Pipe)
     |  Orifice(ID)
     |  
     |  Square-edged orifice plate
     |  
     |  Method resolution order:
     |      Orifice
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, ID)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class ParallelPlateRelief(builtins.object)
     |  ParallelPlateRelief(Springs, Plate, Supply_pipe)
     |  
     |  #Parallel Plate relief valve designed by Fermilab
     |  
     |  Methods defined here:
     |  
     |  P_open(self)
     |      Calculate pressure required to fully open Parallel Plate relief
     |  
     |  P_set(self)
     |      "
     |      Calculate set (lift) pressure of the Parallel Plate relief
     |  
     |  __init__(self, Springs, Plate, Supply_pipe)
     |      Initiate Parallel Plate instance.
     |      
     |      Springs: dictionary containing 'N' - number of springs, 'k' - spring rate, and 'dx_precomp' - pre-compression length
     |      Plate: dictionary containing 'OD_plate' - OD of the plate, 'OD_O_ring' - OD of the O-Ring installed, and 'W_plate' - plate weight
     |      Supply_pipe: Pipe/Tube object of upstream pipe
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Pipe(builtins.object)
     |  Pipe(D_nom, SCH=40, L=<Quantity(0, 'meter')>)
     |  
     |  NPS pipe class.
     |  
     |  Methods defined here:
     |  
     |  __init__(self, D_nom, SCH=40, L=<Quantity(0, 'meter')>)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class PipeTee(Tee, Pipe)
     |  PipeTee(D_nom, SCH=40, direction='thru')
     |  
     |  NPS Tee fitting.
     |  
     |  Method resolution order:
     |      PipeTee
     |      Tee
     |      abc.ABC
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, D_nom, SCH=40, direction='thru')
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __abstractmethods__ = frozenset()
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Tee:
     |  
     |  K
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Piping(builtins.list)
     |  Piping(Fluid, Pipes=[])
     |  
     |  Piping system defined by initial conditions and structure of 
     |  pipe elements.
     |  
     |  Method resolution order:
     |      Piping
     |      builtins.list
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  K(self)
     |      Converting and adding flow coefficients K to same area.
     |  
     |  P_in(self, m_dot, P_out=<Quantity(0, 'pound_force_per_square_inch_gauge')>, P_min=<Quantity(0, 'pound_force_per_square_inch_gauge')>, P_max=<Quantity(200, 'bar')>)
     |      Calculate upstream pressure given mass flow and downstream pressure.
     |      
     |      :m_dot: mass flow
     |      :P_out: downstream pressure
     |      :P_min: min expected pressure; should be lower than actual value
     |      :P_max: max expected pressure; should be higher than actual value
     |  
     |  __init__(self, Fluid, Pipes=[])
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  add(self, *Pipes)
     |  
     |  dP(self, m_dot)
     |      Calculate pressure drop through piping. 
     |      Lumped method using Darcy equation is used.
     |      The pressure dropped is checked for choked condition.
     |  
     |  m_dot(self, P_out=<Quantity(0, 'pound_force_per_square_inch_gauge')>)
     |      Calculate mass flow through the piping using initial conditions 
     |      at the beginning of piping.
     |      Simple solution using Darcy equation is used.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.list:
     |  
     |  __add__(self, value, /)
     |      Return self+value.
     |  
     |  __contains__(self, key, /)
     |      Return key in self.
     |  
     |  __delitem__(self, key, /)
     |      Delete self[key].
     |  
     |  __eq__(self, value, /)
     |      Return self==value.
     |  
     |  __ge__(self, value, /)
     |      Return self>=value.
     |  
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |  
     |  __getitem__(...)
     |      x.__getitem__(y) <==> x[y]
     |  
     |  __gt__(self, value, /)
     |      Return self>value.
     |  
     |  __iadd__(self, value, /)
     |      Implement self+=value.
     |  
     |  __imul__(self, value, /)
     |      Implement self*=value.
     |  
     |  __iter__(self, /)
     |      Implement iter(self).
     |  
     |  __le__(self, value, /)
     |      Return self<=value.
     |  
     |  __len__(self, /)
     |      Return len(self).
     |  
     |  __lt__(self, value, /)
     |      Return self<value.
     |  
     |  __mul__(self, value, /)
     |      Return self*value.
     |  
     |  __ne__(self, value, /)
     |      Return self!=value.
     |  
     |  __repr__(self, /)
     |      Return repr(self).
     |  
     |  __reversed__(self, /)
     |      Return a reverse iterator over the list.
     |  
     |  __rmul__(self, value, /)
     |      Return value*self.
     |  
     |  __setitem__(self, key, value, /)
     |      Set self[key] to value.
     |  
     |  __sizeof__(self, /)
     |      Return the size of the list in memory, in bytes.
     |  
     |  append(self, object, /)
     |      Append object to the end of the list.
     |  
     |  clear(self, /)
     |      Remove all items from list.
     |  
     |  copy(self, /)
     |      Return a shallow copy of the list.
     |  
     |  count(self, value, /)
     |      Return number of occurrences of value.
     |  
     |  extend(self, iterable, /)
     |      Extend list by appending elements from the iterable.
     |  
     |  index(self, value, start=0, stop=9223372036854775807, /)
     |      Return first index of value.
     |      
     |      Raises ValueError if the value is not present.
     |  
     |  insert(self, index, object, /)
     |      Insert object before index.
     |  
     |  pop(self, index=-1, /)
     |      Remove and return item at index (default last).
     |      
     |      Raises IndexError if list is empty or index is out of range.
     |  
     |  remove(self, value, /)
     |      Remove first occurrence of value.
     |      
     |      Raises ValueError if the value is not present.
     |  
     |  reverse(self, /)
     |      Reverse *IN PLACE*.
     |  
     |  sort(self, /, *, key=None, reverse=False)
     |      Stable sort *IN PLACE*.
     |  
     |  ----------------------------------------------------------------------
     |  Static methods inherited from builtins.list:
     |  
     |  __new__(*args, **kwargs) from builtins.type
     |      Create and return a new object.  See help(type) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes inherited from builtins.list:
     |  
     |  __hash__ = None
    
    class Tee(abc.ABC)
     |  Tee(direction)
     |  
     |  Abstract Tee class. __init__ method is abstract to avoid instantiation of this class.
     |  method K defines flow resistance calculation.
     |  
     |  Method resolution order:
     |      Tee
     |      abc.ABC
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, direction)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  K
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __abstractmethods__ = frozenset({'__init__'})
    
    class Tube(Pipe)
     |  Tube(OD, wall=<Quantity(0, 'meter')>, L=<Quantity(0, 'meter')>)
     |  
     |  Tube, requires OD and wall thickness specified
     |  
     |  Method resolution order:
     |      Tube
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, OD, wall=<Quantity(0, 'meter')>, L=<Quantity(0, 'meter')>)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class TubeTee(Tee, Tube)
     |  TubeTee(OD, wall, direction='thru')
     |  
     |  Tee fitting based.
     |  
     |  Method resolution order:
     |      TubeTee
     |      Tee
     |      abc.ABC
     |      Tube
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, OD, wall, direction='thru')
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __abstractmethods__ = frozenset()
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Tee:
     |  
     |  K
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class VJ_Pipe(Pipe)
     |  VJ_Pipe(D_nom, SCH, L, VJ_D, VJ_SCH=5)
     |  
     |  Vacuum jacketed pipe.
     |  
     |  Method resolution order:
     |      VJ_Pipe
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, D_nom, SCH, L, VJ_D, VJ_SCH=5)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class V_Cone(Pipe)
     |  V_Cone(D, beta, Cf, SCH=40)
     |  
     |  McCrometer V-Cone flowmeter.
     |  
     |  Method resolution order:
     |      V_Cone
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, D, beta, Cf, SCH=40)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length
    
    class Valve(Pipe)
     |  Valve(ID, Cv)
     |  
     |  Generic valve with known Cv.
     |  
     |  Method resolution order:
     |      Valve
     |      Pipe
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, ID, Cv)
     |      Initiate instance of the Pipe class.
     |      
     |      :D_nom: nominal diameter of piping; can be dimensionless or having a unit
     |      :SCH: pip schedule
     |      :L: pipe length
     |      :returns: None
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Pipe:
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  f_T(self)
     |      Calculate Darcy friction factor for complete turbulence for clean steel pipe.
     |      Fitted logarithmic function to data from A-25.
     |      
     |      :returns: Darcy friction factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Pipe:
     |  
     |  Area
     |      Calculate cross sectional area of pipe.
     |      
     |      :returns: pipe cross section area
     |  
     |  ID
     |      Return ID of the Pipe based on NPS table.
     |      
     |      :returns: pipe ID in unit of length
     |  
     |  K
     |      Calculate resistance coefficient for the Pipe element.
     |      
     |      :returns: resistance coefficient
     |  
     |  OD
     |      Return OD of the Pipe based on NPS table.
     |      
     |      :returns: pipe OD in unit of length
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  wall
     |      Return wall thickness of Pipe based on NPS table.
     |      
     |      :returns: pipe wall in unit of length

FUNCTIONS
    Cv_to_K(Cv, ID)
        Calculate resistance coefficient K based on flow coefficient value Cv.
        Based on definition:
        Cv = Q*sqrt(rho/(d_P*rho_w))
        where Q - volumetric flow, rho - flow density
        rho_w - water density at 60 F
        d_P - pressure drop through the valve.
        [Cv] = gal/(min*(psi)**0.5)
    
    K_to_Cv(K, ID)
        Calculate flow coefficient Cv based on resistance coefficient value K.
        Based on definition:
        Cv = Q*sqrt(rho/(d_P*rho_w))
        where Q - volumetric flow, rho - flow density
        rho_w - water density at 60 F
        d_P - pressure drop through the valve.
        [Cv] = gal/(min*(psi)**0.5)
    
    beta(d1, d2)
        Calculate beta = d/D for contraction or enlargement.
    
    dP_darcy(K, rho, w)
        Darcy equation for pressure drop.
        K - resistance coefficient
        rho - density of flow at entrance
        w - flow speed
    
    equivalent_orifice(m_dot, dP, Fluid=<heat_transfer.cp_wrapper.ThermState object at 0x10cbe9860>)
        Calculate ID for the equivalent square edge orifice (Cd = 0.61) for given flow and pressure drop.
    
    log(...)
        log(x, [base=math.e])
        Return the logarithm of x to the given base.
        
        If the base not specified, returns the natural logarithm (base e) of x.
    
    log10(x, /)
        Return the base 10 logarithm of x.
    
    sin(x, /)
        Return the sine of x (measured in radians).
    
    sqrt(x, /)
        Return the square root of x.
    
    to_mass_flow(Q_std, Fluid=<heat_transfer.cp_wrapper.ThermState object at 0x10cbe9860>)
        Calculate mass flow for given volumetric flow at standard conditions.
    
    to_standard_flow(flow_rate, Fluid)
        Converting volumetric flow at certain conditions or mass flow to 
        flow at NTP.

DATA
    Air = <heat_transfer.cp_wrapper.ThermState object>
    CP_const_unit = {'Cpmass': (37, <Unit('joule / kelvin / kilogram')>), ...
    CP_inputs = {'DmassHmass': 30, 'DmassP': 18, 'DmassQ': 8, 'DmassSmass'...
    NPS_table = {0.125: {'OD': <Quantity(0.405, 'inch')>, 5: <Quantity(0.0...
    P_NTP = <Quantity(14.7, 'pound_force_per_square_inch')>
    T_NTP = <Quantity(68, 'degF')>
    __location__ = '/Users/skoshelev/repo/heat_transfer'
    __warningregistry__ = {'version': 11}
    logger = <Logger heat_transfer (DEBUG)>
    pi = 3.141592653589793
    ureg = <pint.registry.UnitRegistry object>

FILE
    /Users/skoshelev/repo/heat_transfer/piping.py


