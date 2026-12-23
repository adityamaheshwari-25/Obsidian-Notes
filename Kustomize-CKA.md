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

  
