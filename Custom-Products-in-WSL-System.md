## Customizing Registration

You can configure custom products to register in the WSL first boot sequence.
Then the users can register a different product than the installed one. The
reason is to ship a single WSL image with SLES but allow registering SLES
or SLED product depending on the user preference.

![wsl_selection](https://user-images.githubusercontent.com/907998/196693215-0ab65335-ffcb-4030-ab0c-df8fe0b4567d.png)

*Note: This requires `yast2-firstboot-wsl` >= 4.4.10 or >= 4.5.4. and
`yast2-registration` >= 4.4.23 or >= 4.5.6.*


### Prerequisities

- Install the `yast2-firstboot-wsl` package
- Make sure the `firstboot_wsl_product_selection` and `registration` steps
  are enabled in `/etc/YaST2/firstboot-wsl.xml` file (they are by default)

### Configuration

Then create the `/etc/YaST2/products.yaml` file with the list of products
to register. See the [registration documentation](
https://github.com/yast/yast-registration/wiki/Products-from-YAML-File)
for more details.

Then [enable the first boot system](
https://github.com/yast/yast-firstboot#testing-environment) as usually.


## Links

- JIRA feature: https://jira.suse.com/browse/PED-1380
- Implementation PR:
  [yast-registration#581](https://github.com/yast/yast-registration/pull/581),
  [yast-firstboot#140](https://github.com/yast/yast-firstboot/pull/140)