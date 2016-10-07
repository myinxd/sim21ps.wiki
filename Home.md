# Wiki
Welcome to the sim21ps wiki!

## Works to be done during this week
- [ ] Rewrite the py scripts, add more properties.
- [ ] Learn how to package the codes. 
- [ ] Learn `Sphinx` grammar.

## Some useful links
- [Sphinx guide (zh)](http://zh-sphinx-doc.readthedocs.io/en/latest/)
- [GitHub markdown](https://guides.github.com/features/mastering-markdown/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [Differences between Python2.x and 3.x](http://www.cnblogs.com/codingmylife/archive/2010/06/06/1752807.html)

## Works to be done today (2016/10/04)
- [ ] Read `structuring your project` in the book 'The hitchhiker's guide to python'
- [ ] Try to solve the sub-pixel rendering problem
- [ ] Read the papers on AGN, try to make your own classifications 

## Angular diameter distance (2016/10/04)
It is defined in terms of an objects physical size, x, and $\theta$ the angular size of the object as viewed from the observer (e.g. earth). The angular diameter distance gets smaller with increasing redshift.[`[1]`](https://en.wikipedia.org/wiki/Angular_diameter_distance).

To get x under ($\theta$,z), `d_A` should be generated. Thus, the Lambda-CDM model is introduced, which can be calculated by the cosmology module in astropy package.

````python
from astropy.cosmology import FlatLambdaCDM
# Hubble constant at z = 0    
H0 = 71.0 # [km/s/Mpc]
# Total matter density
Om0 = 0.27
# dA at z
dA = FlatLambdaCDM(H0,Om0)
# Real object scalar x
x = dA/theta
````

## Some problems should be solved (2016/10/05)
- [ ] basic_params, the mapping between object scale and pixel
- [ ] pyDraw, a __main__ function should be added
- [ ] conf.spec should be added.

## Works today (2016/10/07)
- [ ] Read the healpix paper and understand the mapping mechanism. (Ref: [healpy](http://healpy.readthedocs.io/en/latest/))
- [ ] Understand the nyquist sampling theorem on two dimensional situation.