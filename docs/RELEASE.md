
# Releasing the Code

The code is manually built and released in GitHub.  I don't release often enough for it to be worth building a more automated process.

1. Set up release information:

```
$ export GTML_VERSION=3.6.1
$ export GTML_DATE=$(date +'%d %b %Y')
```

2. Update the version:

```
$ sed -i "s/^Version $GTML_VERSION\s\s*unreleased/Version $GTML_VERSION     $GTML_DATE/g" Changelog
$ sed -i "s/^# Version:.*$/# Version:      $GTML_VERSION/g" gtml
$ sed -i "s/^\"GTML version .*,$/\"GTML version $GTML_VERSION,/g" gtml
$ git commit -m "Release $GTML_VERSION" Changelog gtml
$ git push
```

3. Tag the release

```
$ git tag -a v$GTML_VERSION -m "Release $GTML_VERSION"
$ git push origin v$GTML_VERSION
```

4. Build the tarball from the tag

The tarball is built from the tag, not the working tree, so it contains only committed files, and only the explicitly listed paths.  All contents must be under a single top-level `gtml-<version>/` directory, because Debian's tag2upload rejects an upstream tarball that does not have one.

```
$ git archive --format=tar --prefix=gtml-$GTML_VERSION/ v$GTML_VERSION \
    gtml Changelog LICENSE CREDITS README.md docs | gzip -n > gtml-$GTML_VERSION.tar.gz
$ tar tzf gtml-$GTML_VERSION.tar.gz | grep -v "^gtml-$GTML_VERSION/"   # should print nothing
```

5. [Create a new release](https://github.com/pronovic/gtml/releases/new) at GitHub from the existing tag, attaching the tarball generated above

