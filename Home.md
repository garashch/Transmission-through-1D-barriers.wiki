Welcome to the Transmission-through-1D-barriers wiki!

To compile '*.f' with gfortran type 'make *.x' which includes 'pot.inc' defining the system parameters
If you change the latter RECOMPILE

trans_eck.f trans_rec.f compute transmission probability  for a range of energies

trans_sub.f will compute the probability  for a single given energy; the subroutine is a module that can be 
included into other codes (don't forget 'pot.inc')
