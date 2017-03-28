The OpenQuake engine supports GMPEs defined through a set of tables instead of the classical analytical description. In this page we provide a short description of the procedure to be adopted for the construction of a tabular GMPE. 

The construction of a tabular GMPE for the OpenQuake engine starts with the preparation of a .hdf5 formatted file (more information about hdf5 data model is available here https://support.hdfgroup.org/HDF5/). 

The .hdf5 file has the following structure:

    - Dataset
        - name: Distances
    - Dataset
        - name: Mw
    - Group
        - name: IMLs
    - Group
        - name: Total 

The `Distances` dataset contains a vector of `m` magnitude values and has one attribute called `metric`. The value of the `metric` attribute corresponds to one of the possible labels specifying the site-rupture metrics supported by the OpenQuake-engine (e.g. `rhypo`, `rjb`, 'rrup'; see [here](https://github.com/gem/oq-hazardlib/blob/master/openquake/hazardlib/gsim/base.py#L789)).

The `Mw` contains a vector of magnitude values spanning the entire range of magnitudes admitted by the GMPE.


