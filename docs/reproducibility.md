# Reproducibility notes

Run scripts from the repository root because paths are relative. The source scripts are preserved byte-for-byte; the changes are organizational and documentary.

## Execution order
1. Generate full-order snapshots with 01_full_order_solver.py.
2. Generate POD_data.npz with 02_pod_decomposition.py.
3. Run 03_galerkin_pod.py for each Reynolds number and each rank (2 and 74) required by visualization. Its default is Re=1000, rank=74; edit the parameters for other runs.
4. Run 04_pod_autoencoder_lstm.py and 05_convolutional_autoencoder_lstm.py.
5. Reconcile output names and plotting issues below, create Plots/, then run 06_visualization.py.

## Known issues from static inspection
- np.int is removed in NumPy 1.24; replace with int or use a compatible legacy environment.
- Neural scripts use private TensorFlow/Keras serialization APIs and pickle; modern Keras compatibility is unverified. Never load untrusted pickle files.
- Plotting expects CPU_NonPOD and GPU_CNN_AE prefixes, whereas training scripts write NonPOD and CNN_AE.
- POD reconstruction in the plotting script indexes tbasis[n,:nr] instead of tbasis[:,:nr].
- The solver velocity function assigns both velocity expressions to u; review the second assignment to v and validate the CFL diagnostic.
- Plotting uses legacy LaTeX configuration and assumes Plots/ exists.
- Full-order snapshots and ensemble predictions require substantial memory, disk space and runtime.

No full numerical run or dependency validation has been performed. Preserve a reference baseline and validate any scientific corrections separately.
