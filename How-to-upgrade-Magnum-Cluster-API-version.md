# To apply new release
Once a new release is published, a new container image with that version is published to `quay.io/vexxhost/magnum-cluster-api`. So, you just need to run the following cmd to update the image tag in `Atmosphere` project.
```sh
earthly +pin-images
```
It will fetch the hash value of the current head image and set it in `roles/default/vars/main.yaml` file. Then you can run `ansible-playbook` or `poetry` command to deploy/upgrade atmosphere as normal.

# To apply main branch (not released yet)
If you want to apply patches merged into main branch but not released yet, you can follow this instruction.
- First, build a new container image by running image workflow with `Push images to Container Registry` enabled at https://github.com/vexxhost/magnum-cluster-api/actions/workflows/image.yml.
- Once the workflow is successfully finished, new images will be pushed to `quay.io/vexxhost/magnum-cluster-api`. You can get the exact image tag hash value from the workflow log.
- Update the image tags in `roles/default/vars/main.yaml` of atmosphere project. https://github.com/vexxhost/atmosphere/blob/c7c0de94112448522abb8973483da82eb5f937a8/roles/defaults/vars/main.yml#L101-L105
- Run atmosphere playbook again.

Or you can just update the images on-fly using kubectl CLI once you know the image ref but this is not recommended.
```sh
kubectl set image sts/magnum-conductor magnum-conductor=${IMAGE_REF} magnum-conductor-init=${IMAGE_REF} -n openstack
kubectl set image deploy/magnum-api magnum-api=${IMAGE_REF} -n openstack
kubectl set image deploy/magnum-registry registry=${IMAGE_REF} -n openstack
```