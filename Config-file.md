Graph-Cut parameters

    segparams: {}
    segparams: {"pairwise_alpha_per_mm2":30} 
    segparams: {method: multiscale_graphcut, boundary_dilatation_distance: 2, block_size: 6, use_boundary_penalties: True, boundary_penalties_weight: 1 }


Model parameters

    segmodelparams:                                                                 
      params: {covariance_type: full, n_components: 3}
      type: gmmsame
Voxelsize

    working_voxelsize_mm: '"orig*2"'
    working_voxelsize_mm: 2

Standard config:

    autocrop: true
    autocrop_margin_mm: [10, 10, 10]
    data3d: null
    datapath: null
    edit_data: false
    experiment_caption: ''
    lisa_operator_identifier: ''
    manualroi: true
    metadata: null
    output_datapath: /home/mjirik/lisa_data
    output_label: 1
    qt_app: null
    roi: null
    seeds: null
    segmentation_smoothing: false
    segmodelparams:
      params: {covariance_type: full, n_components: 3}
      type: gmmsame
    segparams: {pairwise_alpha_per_mm2: 45}
    series_number: null
    slab: {}
    smoothing_mm: 4
    texture_analysis: null
    viewermax: 225
    viewermin: -125
    volume_unit: ml
    working_voxelsize_mm: 2
    