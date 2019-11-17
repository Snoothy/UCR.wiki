UCR supports inheritance for profiles to avoid redundant configuration across multiple profiles. A child profile will inherit all mappings from its parent profile allowing you to make partial or complete profiles which can be amended in the child profiles.

![Profile inheritance](img/UCR-profile-inheritance.png)



Devices, mappings and filters are inherited. Activating the `Favorite game` profile will also activate all the mappings in the `Steam` profile. This allows you to quickly create slightly different profiles for the same device configurations.

It is also possible to override mappings in a parent profile by adding a new mapping with the same name to a child profile. This effectively disables the configuration of the mapping in the parent profile with the same name. Below example overrides the `A button` mapping of the parent `Steam` profile in order to use a different input button.

![Override mapping](img/UCR-override-mapping.png)