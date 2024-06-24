# Redback Operating Envelopes

Redback provide a feature, which isn't surfaced in the portal or mobile app called an Operating Envelope. This Operating Envelope, sets the "boundaries" for your "site" and is a site level control not an Inverter control.
Essentially, the 'Envelope' establishes what are the maximums of various parameters that the site is allowed to perform. These boundaries will curtail any other attempts to make the Redback inverter import/export, charge/discharge your battery.

## Use case Scenarios

### Solar FIT Curtailment

Probably one of the primary use cases for the 'Envelope' is for curtailing your solar exports into the Grid, for example if your an Amber Energy Customer and can be exposed to negative feed in spot prices. By using the envelope you could establish that between 9am and 2pm on a particular day that between those times your site cannot export any power to the grid. But can still import or charge the Battery.

## Understanding how the Operating Envelope works

Consider that a Redback Site is a location, and that location could have 1 or more Redback Inverters operating, which are all sharing and interacting with the sites single connection to the Grid, (1 phase or 3 phase, we will consider a single connection). The operating envelope enables us to shape what power flows as measured at the point of connection to the Grid can occur.

> [!NOTE]
> While the Redback API for Operating Envelopes as an option to set an envelope on the site or NMI, this Home Assistant Intergration as at version 2.6.7 is only supporting setting at the site level. A furutre update may enable an Operating Envelope at the NMI if there is demand for this.


The power shaping parameters provided with the Operating Envelope are:

- 


