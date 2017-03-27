The OpenQuake engine supports GMPEs defined through a set of tables instead of the more classical analytical description. In this page we provide a short description of the procedure to be adopted for the construction of a tabular GMPE. The implementation of the `GMPETable` is accessible at this link https://github.com/gem/oq-hazardlib/blob/master/openquake/hazardlib/gsim/gsim_table.py). 

The .hdf5 file has the following structure:

    - Dataset
        - name: Magnitude
    - Dataset
        - name: Mw
    - Group
        - name: IMLs
    - Group
        - name: Total 




