Welcome to the biogen-corporation wiki!

## TODO

- [ ] Campaign story notes
- [ ] Naming scheme
- [ ] Design notes

## Notes

### Instance Path Resolution

- Open `<repo>/source/maps/kennel/dog.vmf`
- There is an instance with the path `instances/bone`
- First Hammer will try `<repo>/source/maps/kennel/instances/bone` (Relative to the open map)
- Next it will try  `<repo>/source/maps/instances/bone` (Relative to the highest level folder called "maps")
- Finally it will try `<searchpaths>/tilegen/instances/instances/bone` (relative to the InstancePath for all SearchPaths in gameinfo.txt)
