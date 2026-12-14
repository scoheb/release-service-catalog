
# Creating Pulp Resources

## setup
* obtain the value of the field `cli.toml` from the pulp secret in the managed secret yaml.
* copy contents of field `cli.toml` to ~/.config/pulp/cli.toml
## create
```
$ ./create-pulp-resources.sh konflux-release-integration-tests "source,x86_64,s390x,ppc64le,aarch64"
```

## Published versus unpublished RPM conflicts

`pulp_unpublished_rebuild.py` checks that an unpublished RPM with the same
NEVRA and a different digest can be replaced, while a published RPM conflict
is rejected. It creates uniquely named repositories and distributions and
removes them when finished.

Run it with `rpmbuild`, the `pulp` CLI, and `release_service_utils` installed.
The Pulp CLI config must permit repository creation in a disposable test domain:

```bash
python3 integration-tests/push-rpms-to-pulp/utils/pulp_unpublished_rebuild.py \
  --config /path/to/cli.toml --domain my-test-domain
```
