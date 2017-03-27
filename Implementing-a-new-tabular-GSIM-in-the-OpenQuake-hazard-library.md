The OpenQuake engine supports GMPEs defined through a set of tables instead of the more classical analytical description. In this page we provide a short description of the procedure to be adopted for the construction of a tabular GMPE. The implementation of the `GMPETable` is accessible at this link https://github.com/gem/oq-hazardlib/blob/master/openquake/hazardlib/gsim/gsim_table.py). 

The .hdf5 file has the following structure:

    - Dataset
        - name: Distances
    - Dataset
        - name: Mw
    - Group
        - name: IMLs
    - Group
        - name: Total 

The `Distances` dataset contains a vector of `m` magnitude values and has one attribute called `metric`. The value of this attribute corresponds to one of the site-rupture metrics supported by the OpenQuake-engine such as `rhypo` or `rjb`.

The `Mw` contains 


