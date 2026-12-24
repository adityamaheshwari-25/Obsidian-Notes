# Kustomize

- Basically we have to customize the deployment for different environment right, so just that's why it is used, main motive of this is this only.
- You basically have two things here: base and overlays.
- <img width="929" height="485" alt="image" src="https://github.com/user-attachments/assets/9e1a9052-527c-4c0a-9b3a-6093c34d7516" />
- <img width="862" height="464" alt="image" src="https://github.com/user-attachments/assets/f6b57629-a45d-4c87-8e70-97a7329f56a5" />
- <img width="837" height="414" alt="image" src="https://github.com/user-attachments/assets/f9c51132-e797-43ba-b141-77fd6d39d427" />
- So here we don't use any templating systems like Helm.
- Its very simple, just we have to define the base and overlays that's it, done, not like complex helm templating and all.
- Helm vs Kustomize
  So helm uses go templates to allow assigning variables to properties.
  helm is also used for the same issue, but they differ in the way how they solve the same problem, and their best use depends on the project you are building.

  For Helm:
  <img width="504" height="423" alt="image" src="https://github.com/user-attachments/assets/384af002-b591-4f99-968b-3b3ef0eafa00" />
  <img width="870" height="302" alt="image" src="https://github.com/user-attachments/assets/8ad6fcf0-32c7-4524-858c-6667d53f28eb" />

- you have file called kustomization.yaml which the Kustomize look at. and when you do kustomize build blah blah, they you get the final version version of the manifest, how it looks like.
- <img width="896" height="389" alt="image" src="https://github.com/user-attachments/assets/108a5b2d-121c-4bed-af68-03562e24d320" />
- <img width="918" height="427" alt="image" src="https://github.com/user-attachments/assets/72e908ce-838a-4b23-83d6-727d52621d6f" />
- <img width="579" height="300" alt="image" src="https://github.com/user-attachments/assets/d8cf32ef-08ee-42aa-9187-01db05748632" />
- <img width="308" height="271" alt="image" src="https://github.com/user-attachments/assets/6c1b5217-c215-41b7-ad81-e86f6da5f6fc" />
- For Multiple Directories, we have to have kustomization.yaml file for our ease.
<img width="883" height="428" alt="image" src="https://github.com/user-attachments/assets/e7877b71-6fd3-46d1-aa46-c866ed9427b7" />

- Much better way of handling Multiple directories now, like having kustomization.yaml file in every sub folder and then simply adding the subfolder in the main/root kustomization.yaml file, simple as that.
- Tranformers: Through this we can basically modify the Kubernetes config.

Transformers in Kustomize are built-in rules or custom plugins that automatically modify Kubernetes YAML manifests during kustomize build, eliminating the need to manually edit base files across different environments. Common built-in transformers let you apply broad, cross-resource changes like setting a shared namespace, adding labels or commonAnnotations, attaching a namePrefix or nameSuffix, updating container images and tags, or adjusting replicas counts—making them distinct from patches, which target specific fields on individual resources. In practice, teams keep a clean base/ configuration and layer environment-specific overlays (such as dev or prod) on top, where transformers execute in a fixed sequential order so changes stack predictably; for advanced needs beyond standard fields, Kustomize also supports custom transformer configurations (fieldSpec) and KRM function plugins.

- <img width="816" height="371" alt="image" src="https://github.com/user-attachments/assets/eb18c959-da16-4987-a693-38b10f204ca0" />

- An image transformer in Kustomize is a built-in configuration feature defined under the images field in kustomization.yaml that lets you update container image names and tags across Kubernetes manifests without manually editing the original resource files. It scans all manifests for containers matching the target image specified by the name property—which refers strictly to the image name rather than the container name—and swaps it using newName (e.g., changing nginx to haproxy), updates its version with newTag (e.g., setting 2.4), or combines both fields to produce an updated reference like haproxy:2.4. This ensures consistent, automated image updates across different deployment environments while keeping base YAML files untouched.
<img width="933" height="460" alt="image" src="https://github.com/user-attachments/assets/9705c424-1e76-421f-b6a9-b6ccc9abf5c0" />

for new tag:
<img width="933" height="460" alt="image" src="https://github.com/user-attachments/assets/d17278d2-5328-4d76-baa0-387a905fd62a" />

<img width="919" height="440" alt="image" src="https://github.com/user-attachments/assets/37636361-edac-459f-af3f-9fba109236d6" />

- Patches in Kustomize
<img width="851" height="475" alt="image" src="https://github.com/user-attachments/assets/2ccf01ec-daf2-46ff-80bb-d470ac6a6df9" />

- Common transformers are usually used across the board, while the patches are used for specific elements or files....it's understood by the name itself "patch".

- <img width="917" height="455" alt="image" src="https://github.com/user-attachments/assets/8760251c-ffeb-44ca-adb6-ee2d61e30ab0" />

- There are actually two types of patches:
<img width="845" height="416" alt="image" src="https://github.com/user-attachments/assets/94d9a638-2be9-43f2-998d-5244b80e668e" />

- <img width="947" height="421" alt="image" src="https://github.com/user-attachments/assets/12dbd6c9-c78f-4afc-b11c-372321da4bd2" />

- <img width="905" height="423" alt="image" src="https://github.com/user-attachments/assets/7c865c6e-b7f3-4605-84c3-9adaf52cf9bd" />

- <img width="912" height="460" alt="image" src="https://github.com/user-attachments/assets/401cf9b6-cb12-4db6-8b7f-601517d837b6" />

- <img width="898" height="461" alt="image" src="https://github.com/user-attachments/assets/56e1de81-6a63-4d7f-8509-435820ad6d22" />

- <img width="926" height="451" alt="image" src="https://github.com/user-attachments/assets/9697c4ea-ff93-490d-b842-ffcbc448a55f" />

- <img width="905" height="466" alt="image" src="https://github.com/user-attachments/assets/a2d1dd38-812e-4438-910f-a5d362cdef71" />

- <img width="913" height="492" alt="image" src="https://github.com/user-attachments/assets/cf64221f-9a63-45c1-9b50-7b6e34deae6e" />

- Kustomization project file structure with the base, overlays(patches basically)
<img width="924" height="449" alt="image" src="https://github.com/user-attachments/assets/365d3d57-87d0-4740-82f4-d5f55561cb50" />

- Its just the matter of providing patches on the per environment basis now.
<img width="959" height="482" alt="image" src="https://github.com/user-attachments/assets/dbf70f39-059c-41b4-988f-4fb38208225e" />

- and as you can see you can have other k8s config files per environment basis...

- you can have a more flexible and scalable kinda folder as you want...like this, this is one of the example, 
<img width="415" height="530" alt="image" src="https://github.com/user-attachments/assets/56e57540-270a-4305-a7c6-f80f6f47949e" />

- Components: Components are just reusable blocks of Kubernetes Config, that's it. Like you have reusable components in the React right, the same way. Like a reusable block of code.
<img width="877" height="202" alt="image" src="https://github.com/user-attachments/assets/2c8eea70-3b97-48c1-9b4e-f76a9f4e246f" />

- <img width="938" height="396" alt="image" src="https://github.com/user-attachments/assets/6f6c267d-3a70-44cf-83bc-d8ee8d64c099" />
Just importing the respective components.

- Folder structure of Kustomize with component:
<img width="934" height="443" alt="image" src="https://github.com/user-attachments/assets/ae8011c1-b792-492c-8e41-6bdd34c0a398" />

- <img width="930" height="467" alt="image" src="https://github.com/user-attachments/assets/e3bd69b5-2f2a-438d-b19d-ece8301284d6" />

<img width="907" height="446" alt="image" src="https://github.com/user-attachments/assets/9d696e8f-40d6-4fc2-8948-7fd082f67d70" />

---




  
