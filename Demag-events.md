# Commutation event, demagnetization event and zero crossing event

Credits: David Swanson

The controller software monitors three events which occur during rotor rotation. These three events are Commutation,Demagnetization,and Zero 
Crossing. These events always happen in a set sequence.

The Commutation event (C-event) occurs when the controller steps to the next phase. The act of commutating to the next step will cause a voltage spike in the just-turned-off phase to appear due to the winding inductance.

For a low-side driven phase, the spike is positive – a diode above the supply voltage. For a high-side driven phase, the spike is clamped to 
just below ground. The voltage is limited by the intrinsic diodes of the inverter MOSFETS.

The voltage spike will remain as long as the current in that phase is decaying. The controller waits until this inductive current has dissipated before monitoring this phase for BEMF.

Otherwise, this inductive spike looks like a zero crossing event has already occurred and messes up everything. This wait time is 
the Demagnetization event (or D-event).

The next event in the sequence is the Zero Crossing event (or Z-event). The controller monitors the unused phase to determine when the BEMF crosses zero (or near zero) Volts. This event tells the controller where the rotor is.

With timing based on rotor speed, the controller determines when to perform the next commutation (or C-event). The controller repeats 
the sequence of C-event, D-event, Z-event (and back to C-event) to keep the rotor spinning.

![imagen](https://github.com/bird-sanctuary/bluejay/assets/2889851/f2891112-70cb-4a32-a0f1-39ac609fd03b)

Relationship between Commutation, Demagnetization, and ZeroCrossing Events.

![imagen](https://github.com/bird-sanctuary/bluejay/assets/2889851/168c744c-1170-4dc6-a7e8-5141ccbb5184)

In the image T1 & T4 are the demagnetization events when back EMF is monitored with a scope. The phase commutation event is produced at the beginning of T1 and T4. The zero crossing event is produced when back EMF crosses the middle point between vmin and vmax. Effects produced by pwm commutation are discarded.

