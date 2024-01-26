Welcome to the LenaLassinantti wiki!

| **Old **                                                       | **New **                                               | **Notes **                       | **File**                                      |
|----------------------------------------------------------------|--------------------------------------------------------|----------------------------------|-----------------------------------------------|
| dataset.model.input.get_r_rfree_sigma().r_free                 | dataset.model.info.r_free                              |                                  | mulch/dataset                                 |
| mtz_object                                                     | mtz                                                    |                                  |                                               |
| dtag                                                           | dlabel                                                 |                                  |                                               |
| five_baz2b_test_dataset_mcd                                    | five_baz2b_test_dataset_cdc                            |                                  | mulch                                         |
| Super (xxx, self)                                              | Super()                                                | xxx can be what ever             |                                               |
| d.model.file.name                                              | d.model.path.name                                      |                                  |                                               |
| dataset.model.crystal.unit_cell                                | dataset.model.info.unit_cell                           |                                  |                                               |
| dataset.model.crystal.crystal_symmetry                         | dataset.model.info.space_group                         |                                  |                                               |
| model.xxx                                                      | model.info                                             |                                  |                                               |
| model.crystal.space_group                                      | model.info.space_group                                 |                                  |                                               |
| filtered_mcd.n_datasets                                        | filtered_cdc.info.n_datasets                           |                                  | mulch reference                               |
| Reference_dataset.model.filename                               | Reference_dataset.model.path                           |                                  |                                               |
| Reference_dataset.data.filename                                | Reference_dataset.data.path                            |                                  |                                               |
| i_reference                                                    | reference_key                                          |                                  | mulch reference                               |
| get_rhigh=lambda d: d.data.mtz_object()max_min_resolution()    | get_rhigh=lambda d: d.data.info.resolution_high        |                                  |                                               |
| get_rfree = lambda d: d.model.input.get_r_rfree_sigma().r_free | get_rfree = lambda d: d.model.info.r_free              |                                  |                                               |
| label                                                          | set_label                                              |                                  |                                               |
| logger.debug                                                   | logger.logger.debug                                    | Old: getLogger, new:Scriptlogger | base/prune                                    |
| atom1                                                          | atom1_dict                                             |                                  |                                               |
| giant/structure/formatting(Labeller)                           | formatting/(ComponentInfoFormatter/_Selectionformatter |                                  | refinement/restraints/occupancy + conformers  |
| Giant/structure/formatting(GenericSelection)                   | formatting/(ComponentInfoFormatter/_Selectionformatter |                                  | refinement/restraints/occupancy + conformers  |
