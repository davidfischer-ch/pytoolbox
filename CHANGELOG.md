# Changelog

Roadmap ? Not so, but you can check this: https://github.com/davidfischer-ch/pytoolbox/issues


## v15.1.1 (2026-12-08)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/15.1.0...15.1.1

### Fix and enhancements

Package:

* Declare the licence as the SPDX expression `EUPL-1.1` and ship `LICENSE.rst` in the distribution
* Require `setuptools` `77` to build (from `61`)


## v15.1.0 (2026-11-27)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/15.0.1...15.1.0

### Minor compatibility breaks

Module `collections`:

* Make the option parameters of the helpers keyword-only
    * `EventsTable(sleep_factor=)`, `EventsTable.get(time_speedup=, default_value=)`
    * `EventsTable.sleep_time(time_speedup=, sleep_factor=)`, `pygal_deque.list(fill=)`
    * `flatten_dict(key_template=)`, `window(delta=)`
    * `swap_dict_of_values(type=, method=)`, `to_dict_of_values(type=, method=)`

### Features

Module `collections`:

* Add a keyword-only `deep` mode to `merge_dicts`, merging the nested mappings at every depth into
  copies
    * Keep a mapping shared by several keys, or holding itself, shared in the result, each merged
      once

### Fix and enhancements

Module `collections`:

* Suppress only `IndexError` in `pygal_deque.append` and `pygal_deque.list`, which hid every
  exception
* Type `swap_dict_of_values`, `to_dict_of_values` and `window` with their element types, and
  `flatten_dict` with `dict[str, Any]`


## v15.0.1 (2026-11-20)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/15.0.0...15.0.1

### Minor compatibility breaks

Package:

* Require Django `6.1` in the `django` extra, the first defining `DeferredAttribute.fetch_many`,
  which `django.models.mixins` reads at import

### Fix and enhancements

Module `django.models.mixins`:

* Validate in a save limited to some fields every uniqueness and constraint check naming a field it
  writes, its other fields read as they stand, which the database refused with an `IntegrityError`
  instead
* Let an instance built by `__new__` alone take field values, which raised `AttributeError`

Docs:

* Describe in v15.0.0's Migrations how to edit the historical migrations naming the removed mixins


## v15.0.0 (2026-11-20)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.13.1...15.0.0

### Major compatibility breaks

Package:

* Rename the module constants `*_REGEX` to `*_PATTERN`, and the class attributes `*_regex` to
  `*_pattern`, with no alias: see Migrations

Module `django.models.mixins`:

* Merge the model mixins into `BatteriesIncludedModelMixin`, one `save()` set up by class attributes
    * Replace `AutoForceInsertMixin`, `AutoRemovePKFromUpdateFieldsMixin`, `AutoUpdateFieldsMixin`,
      `CallFieldsPreSaveMixin`, `PublicMetaMixin`, `RelatedModelMixin`, `ReloadMixin` and
      `ValidateOnSaveMixin` by `BatteriesIncludedModelMixin`
    * Replace `StateTransitionEventsMixin`, `StateTransitionPreconditionMixin` and
      `UpdatePreconditionsMixin` by `BatteriesIncludedModelMixin`, a state machine on a model
      declaring `states`
    * Set `track_update_fields = False` to save every field, in place of leaving
      `AutoUpdateFieldsMixin` out
    * Set `always_update_fields` to the fields each save limited by `update_fields` writes, in place
      of `AlwaysUpdateFieldsMixin`
    * Set `default_force_update = False` to keep the update of a row read from the database
      unforced: `True` by default
    * Override `get_preconditions` to add preconditions, in place of `pop_preconditions`
    * Put `BetterUniquenessErrorsMixin` between `BatteriesIncludedModelMixin` and `Model` in the
      bases
* Return `Preconditions` from `get_preconditions`, a frozen dataclass of `pre_excludes` and
  `pre_filters`, in place of a tuple
    * Name the hook's parameters `pre_excludes` and `pre_filters`, as the save's
* Make `fail` and `noop_skip` keyword-only in `can_transit_to` and `check_state_in`
* Raise `TypeError` from `can_transit_to` on a model declaring no states
* Validate before the fields' `pre_save`, which commits an upload: a save failing its validation
  stores no file
* Validate only the fields a save limited to some fields writes, `Model.clean()` and the checks on
  those fields included
* Guard a transition with a filter on the states leading into the state written, never an exclusion:
  a stored state `states` does not declare, or NULL, moves into no state
* Add `filter_queryset` and `has_lookups` to `Preconditions`
* Raise `precondition_error_class` from any update failing its preconditions, which a save not
  forcing the update turned into an insert when no row matched
* Remove `FasterValidateOnSaveMixin` and `SaveInstanceFilesMixin`
* Remove `apply_preconditions` and `on_post_state_transition`
* Guard with the state's transitions only an update writing `state`, not every save
* Send `post_state_transition` only for a save writing a `state` other than `previous_state`, its
  `update_fields` a `frozenset`
* Set `previous_state` to `Missing` while a deferred `state` is unread, and to the `state` read when
  it loads

Module `django.views.base`:

* Answer 404 from `CancellableDeleteView` for a primary key outside its queryset

Module `filesystem`:

* Remove on a failed `copy_recursive` only the files it wrote and the directories it made, never the
  whole destination
* Refuse in `copy_recursive` a symbolic link to a directory in the destination (`ELOOP`), unless
  `follow_symlinks` is set
* Create the `TempStorage` paths exclusively, private to their owner: an existing path raises
  `FileExistsError`

Module `multimedia.ffmpeg.ffprobe`:

* Make `FFprobe.stream_classes` a read-only mapping, which every instance shared: assign a new
  mapping to a subclass or an instance instead of changing an entry

Module `network.smpte2022.receiver`:

* Remove `FecReceiver.ER_GET_COL_CASCADE` and `ER_GET_ROW_CASCADE`

Module `ssh`:

* Raise `ValueError` from `ssh()` on an empty host

Module `subprocess`:

* Type `CallResult.returncode` as `int | None`, `None` for a process `cmd(communicate=False)` left
  running

Module `validation`:

* Match the whole value in `valid_email` and `valid_filename`, refusing a valid prefix followed by
  more

### Migrations

Module `django.models.mixins`:

* Replace in each historical migration the removed mixins of a `bases=` tuple by
  `pytoolbox.django.models.mixins.BatteriesIncludedModelMixin`, once per tuple
    * Only the model state changes, not the schema: Django detects no change to `bases`, and no new
      migration follows

Renamed constants, the old name removed:

| Old name            | New name              | Module                                                                  |
|---------------------|-----------------------|-------------------------------------------------------------------------|
| `AGENT_START_REGEX` | `AGENT_START_PATTERN` | `ssh`                                                                   |
| `ALL_CAP_REGEX`     | `ALL_CAP_PATTERN`     | `string`                                                                |
| `BIT_RATE_REGEX`    | `BIT_RATE_PATTERN`    | `multimedia.ffmpeg.utils`, re-exported by `multimedia.ffmpeg`           |
| `DEFFERED_REGEX`    | `DEFERRED_PATTERN`    | `django.core.constants`                                                 |
| `DIGIT_REGEX`       | `DIGIT_PATTERN`       | `humanize`                                                              |
| `DURATION_REGEX`    | `DURATION_PATTERN`    | `multimedia.ffmpeg.ffprobe`, re-exported by `multimedia.ffmpeg`         |
| `ENCODING_REGEX`    | `ENCODING_PATTERN`    | `multimedia.ffmpeg.encode`, re-exported by `multimedia.ffmpeg`          |
| `ENCODING_REGEX`    | `ENCODING_PATTERN`    | `multimedia.x264`                                                       |
| `FIRST_CAP_REGEX`   | `FIRST_CAP_PATTERN`   | `string`                                                                |
| `FRAME_MD5_REGEX`   | `FRAME_MD5_PATTERN`   | `multimedia.ffmpeg.ffmpeg`, re-exported by `multimedia.ffmpeg`          |
| `PIPE_REGEX`        | `PIPE_PATTERN`        | `multimedia.ffmpeg.utils`, re-exported by `multimedia.ffmpeg`           |
| `SIZE_REGEX`        | `SIZE_PATTERN`        | `multimedia.ffmpeg.utils`, re-exported by `multimedia.ffmpeg`           |

Renamed class attributes, the old name removed; a subclass overriding one renames it too:

| Old name                          | New name                            | Module                      |
|-----------------------------------|-------------------------------------|-----------------------------|
| `EncodeStatistics.encoding_regex` | `EncodeStatistics.encoding_pattern` | `multimedia.ffmpeg.encode`  |
| `FFprobe.duration_regex`          | `FFprobe.duration_pattern`          | `multimedia.ffmpeg.ffprobe` |
| `TagSet.date_clean_regex`         | `TagSet.date_clean_pattern`         | `multimedia.exif.tag`       |

### Features

Module `comparison`:

* Add `is_equal`, an equality that is an identity or an `==` returning `True`, counting an
  element-by-element comparison as a difference instead of raising

Module `django.models.mixins`:

* Add `get_validation_kwargs` to `BatteriesIncludedModelMixin`, the keyword arguments of the
  validation on save, to override for a validation depending on the model or the save
* Add `get_update_fields`, the fields a save writes, to override for fields written together
* Add `on_state_transition`, called before the validation of a save writing a new `state`, an insert
  with a state included (`previous_state` None): the fields it assigns are validated and written by
  that save, a save limited by `update_fields` included

Module `enum`:

* Add `find_member`, the member of an enum holding a value, or `None` if none does

Module `filesystem`:

* Add `open_safely`, a file written beside its target and moved over it on success, keeping its
  permissions

### Fix and enhancements

Package:

* Build the docs from the package with its `all_but_vision` and `doc` extras, the vision libraries
  mocked, in place of 127 pinned requirements
* Require `sphinx` `9.1` and `sphinx-rtd-theme` `3.1` in the `doc` extra, below their next major

Module `django.forms.mixins`:

* Raise the `AttributeError` raised inside a model's `clean_form` or `init_form`, which the form
  swallowed
* Set `created_by` on a new instance only, not on the edit of a row whose creator is empty

Module `django.models.fields`:

* Keep the `decimal_places` of a `MoneyField` in its migrations, and size its digits for them

Module `django.models.mixins`:

* Keep the fields assigned but left out of a save limited by `update_fields`, for the next save to
  write
* Leave a deferred `state` unread when loading a row, which cost one query per row
* Send no `post_state_transition` for a save writing no field
* Leave a field reloaded, or deferred then loaded, out of the next save, which wrote it back over a
  concurrent change
* Send `post_state_transition` once when a receiver saves the instance again, `previous_state`
  updated first
* Write the fields the model's `clean()` assigns, which a tracked save left out
* Count as assigned only the fields whose value a validation changed, for any `full_clean` or
  `clean_fields`, inside a save or not, and for one that raises, which left every validated field
  written by the next save
* Compare the values a validation cleaned without taking the truth value of `==`, which raised for a
  numpy array
* Track a copy's assignments apart from the original's, which shared one set
* Track the assignments of an instance unpickled before its model built one, which saved nothing
* Save a copy of a row given a new primary key with `track_update_fields` off, which raised
* Write no row matching any of `pre_excludes`, which only refused a row matching all of them
* Guard each table of a model split over several by the save's preconditions, which no table checked
* Keep the preconditions and `check_state` of a save while a save nested in it runs, as a `pre_save`
  receiver's
* Add `asave()`, which forces the insert and the update as `save()` does and takes its keywords
* Raise the precondition error for a row deleted after a guarded update failed, which was inserted
  again
* Leave the outer transaction usable when `BetterUniquenessErrorsMixin` turns a duplicate into a
  validation error, its save run in a savepoint
* Return `Self` from `reload`

Module `django.signals.handlers`:

* Delete the files of a deleted model when a file field is empty or stored without a local path,
  where the delete was rolled back

Module `django.templatetags`:

* Return the plural from `verbose_name_plural`
* Render `string_if_invalid` from the EXIF filters for a value outside their enum, instead of
  raising

Module `django.views.base`:

* Redirect on cancel in `CancellableDeleteView`, where it failed with a 500

Module `django_formtools.views.mixins`:

* Serialize a wizard step's form for its own request in `SerializeStepInstanceMixin`, never for
  every session

Module `exceptions`:

* Let the `MessageMixin` exceptions be pickled and copied

Module `filesystem`:

* Copy a symbolic link to a file as a link in `copy_recursive`, never writing through a link in the
  destination
* Check the size of the copied files alone in `copy_recursive`, and raise the original error of a
  copy failing before it starts
* Change the owner of a link itself in a recursive `chown`, never its target, unless
  `follow_symlinks` is set
* Count a symbolic link by its own size in `get_size`, unless `follow_symlinks` is set

Module `git`:

* Refuse in `clone_or_pull` a directory that is not the root of a repository, and pass `url` and
  `directory` after `--`
* Raise `GitReferenceError` from `get_ref` when git cannot run
* Log the key of `scoped_ssh_key` by its SHA-256 digest, never by a slice of it

Module `multimedia.exif`:

* Map the four flipped EXIF orientations to their rotation, which raised `KeyError`
* Return `None` from `Photo` for a tag value outside its enum, which raised `ValueError`

Module `multimedia.ffmpeg`:

* Keep an encoding running on undecodable bytes in FFmpeg's log, replaced
* Parse a size of `N/A` as `None` in `to_size`, which killed the encoding
* Drain the log in `get_frames_md5_checksum`, which blocked FFmpeg, and checksum every frame
* Return `[]` from `get_media_streams` for a stream of another type, as documented
* Pass a media path starting with `-` or naming a protocol to FFmpeg as a file

Module `network.http`:

* Write a download beside its file, moved over it once complete and matching its hash
* Check the hash of a file already there in `download_ext_multi`, and remove a partial file whatever
  stops the download
* Follow a redirect of `download` to http and https only, streaming the body to the file
* Quote only the scheme of a refused URL in the error

Module `network.rtp`:

* Mark a truncated RTP packet invalid instead of raising `IndexError`

Module `network.smpte2022`:

* Add the SNBase extension bits of a FEC packet once
* Keep `FecReceiver` running at sequence 0, and on late packets or packets already written

Module `serialization`:

* Keep the constructor defaults in `dict_to_object`, `*args` and `**kwargs` left out
* Keep every attribute in `SmartJSONEncoderV2`, named like a dict method or not, and encode an
  object holding `__slots__`

Module `ssh`:

* Pass the host after `--` in `ssh` and `add_fingerprint`, never read as an option

Module `states`:

* Return an empty set from `get_transit_from` for a state no transition leads into, not raise
  `KeyError`
* Declare the class attributes of `StateEnum` for the type checkers

Module `subprocess`:

* Wait for a process `cmd(communicate=False)` launches, which was taken for a failed attempt
* Accept a `str` `input` and `cli_input` in `cmd`
* Log no data `cmd` sends to stdin
* Pass the `rsync` paths after `--`, never read as options

Module `virtualenv`:

* Relocate a virtualenv without rewriting its bytecode or binaries, nor writing through a link

Module `voluptuous`:

* Return the password from `Password`, which a schema replaced with `None`


## v14.13.1 (2026-11-19)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.13.0...14.13.1

### Fix and enhancements

Package:

* Ship `pytoolbox` alone in the wheel, which carried a stale `build/` tree beside it
    * And `docs/source/conf.py`, and `pytoolbox.compat`, removed in 14.13.0
* Require `setuptools` `61` to build


## v14.13.0 (2026-11-19)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.12.6...14.13.0

### Minor compatibility breaks

Package:

* Require Python 3.12, tested on 3.12, 3.13 and 3.14
* Remove `pytoolbox.compat`: import `override` from `typing`
* Require `termcolor` `3.2` at least
* Require `jira` `3.10.4` at least in the `atlassian` extra
* Require `django-datatable-view` `2.1.5` at least in the `django_datatable_view` extra
* Require `selenium` `4` at least in the `selenium` extra
* Replace `ezodf` and `lxml` by `odfpy` in the `pandas` extra

Module `datetime`:

* Raise `NotImplementedError` from `total_seconds` for an unsupported type, not `TypeError`

Module `django.storage`:

* Deprecate `OverwriteFileSystemStorage` and `OverwriteMixin` for Django's `allow_overwrite`
    * Replace `OverwriteFileSystemStorage` by `FileSystemStorage` with `allow_overwrite=True`
    * In `STORAGES`, set its `OPTIONS` to `{'allow_overwrite': True}`
    * Drop `OverwriteMixin` from a `FileSystemStorage` subclass and pass `allow_overwrite=True`
    * django-storages' storages overwrite by default (`file_overwrite`): drop the mixin

Module `django_datatable_view.views.mixins`:

* Deprecate `MultiTablesMixin` for django-datatable-view's `MultipleDatatableMixin`
    * Base the view on `MultipleDatatableView`, or `MultipleDatatableMixin` and a template view
    * Replace `multi_datatables` by `datatable_classes`, a dict of each name to its `Datatable`
    * Rename each `get_<name>_queryset(queryset)` to `get_<name>_datatable_queryset()`
    * Read each table from the context's `<name>_datatable`, not from the `datatables` list
    * Put the labels in the template: `MultipleDatatableMixin` takes none
* Remove `MultiTablesMixin.get_datatable_structure`, built on an API django-datatable-view removed

Module `django_filter.filterset.mixins`:

* Deprecate `RaiseOnUnhandledFieldClassMixin`: `FilterSet` raises on an unhandled field by default
    * Drop the mixin from the filter set's bases
    * Catch `AssertionError`, which `FilterSet` raises, not `NotImplementedError`
    * Set `Meta.unknown_field_behavior` to choose another behaviour

Module `filesystem`:

* Raise `EEXIST` from `symlink` over a regular file, also when the source is missing

Module `itertools`:

* Raise `ValueError` from `chunk` for a length below 1

Module `pandas`:

* Read whole numbers as integers and empty cells as `NaN` in `read_ods`, as pandas does

Module `private`:

* Rename `_parse_kwargs_string` to `parse_kwargs_string`

Module `rest_framework.metadata.mixins`:

* Deprecate `ExcludeRelatedChoicesMixin`: `SimpleMetadata` omits the related choices by default
    * Drop the mixin from the metadata class's bases
    * For field classes added to `related_fields`, drop their `choices` in `get_field_info`

Module `rest_framework.permissions`:

* Remove the `permissions` attribute of `IsAuthenticatedOrTokenHasReadWriteScope`

Module `rest_framework.serializers.fields`:

* Deprecate `StripCharField` for DRF's `CharField`, which strips and rejects blank by default
    * Replace `StripCharField(...)` by `serializers.CharField(...)`, with the same arguments

Module `types`:

* Remove `GenericType`

### Features

Package:

* Add the `all_but_vision` extra, every extra but the vision stack

Module `crypto`:

* Add `Hash`, the protocol of the hash objects `new` and `guess_algorithm` return

Module `deprecation`:

* Add `alias_renamed_methods`: a renamed overridable method stays reachable under its old name
    * Called from a base's `__init_subclass__`, for every class of the MRO
    * The other name forwards to the method a class defines; a class defining both is refused
    * A class defining only the old name gets a `DeprecationWarning` at that method's line
* Move `deprecated` here; `pytoolbox.decorators.deprecated` still imports it

### Fix and enhancements

Package:

* Declare the `packaging` dependency, `22` at least, which `comparison` imports

Module `ai.vision.utils`:

* Cache the downloaded models in a directory private to the user, not in the shared `/tmp`

Module `atlassian`:

* Fix `JiraProject.features` failing on Jira Cloud from its second page

Module `aws.s3`:

* List the objects with `ListObjectsV2` in `list_objects`

Module `console`:

* Fix the colors `toggle_colors` sets being ignored after a first colored output

Module `deprecation`:

* `deprecated` warns at the decorated function's own line, and reads « <name> is deprecated »

Module `django.models.metaclass`:

* Fix `__all__`, misspelled, which left `ABCModelMeta` unexported

Module `django.storage`:

* Fix `OverwriteMixin` ignoring `max_length`: an over-long name is cut the same way at each save
* Replace a symbolic link stored under the name in `OverwriteFileSystemStorage`, not writing through

Module `django.templatetags`:

* Fix `string_if_invalid` always empty: it holds the option of the first DjangoTemplates engine
* Fix `inline` reading a file beside `STATIC_ROOT`, or out of it through a symbolic link
* Fix the `format=` option of `naturalbitrate` and `naturalfilesize` raising `TypeError`

Module `django_datatable_view.views.mixins`:

* Fix `MultiTablesMixin` on django-datatable-view 2: each datatable gets its queryset and URL

Module `juju`:

* Write the YAML files through a temporary file, keeping their mode
* Close the socket `get_ip` opens, and compute the address once

Module `rest_framework.permissions`:

* Fix `IsAuthenticatedOrTokenHasReadWriteScope` granting an OAuth2 token whatever its scope
    * Refuse a token `OAuth2TokenMiddleware` relays: list `OAuth2Authentication` first to grant it

Module `rest_framework.views.mixins`:

* Fix `ActionToQuerysetMixin` and `MethodToQuerysetMixin` sharing one queryset across requests

Module `serialization`:

* Write through a symbolic link and keep the target's mode in `to_file(safe=True)`
* Use a unique temporary file in `to_file(safe=True)`, removed when the write fails


## v14.12.6 (2026-11-14)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.12.5...14.12.6

### Fix and enhancements

Module `django.models.mixins`:

* Fix the save mixins dropping the keywords they do not take: `save(validate=False)` reaches
  `ValidateOnSaveMixin` behind them


## v14.12.5 (2026-11-11)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.12.4...14.12.5

### Fix and enhancements

Module `django.models.mixins`:

* Fix `CallFieldsPreSaveMixin` loading every deferred field on save: a deferred field's `pre_save`
  is skipped
* Fix `ValidateOnSaveMixin` loading every deferred field on save: validation leaves them out


## v14.12.4 (2026-11-02)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.12.3...14.12.4

### Fix and enhancements

Module `django.core.validators`:

* Fix `EmptyValidator` refusing an empty value, which DRF's `ChoiceField` validates: a blank
  `StripCharField` with choices can be cleared through a `ModelSerializer`


## v14.12.3 (2026-10-25)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.12.2...14.12.3

### Fix and enhancements

Module `django.models.fields.mixins`:

* Fix the return type of `OptionsMixin.deconstruct()` to match the `Sequence` of arguments Django
  returns


## v14.12.2 (2026-10-23)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.12.1...14.12.2

### Fix and enhancements

Module `django.models.fields.mixins`:

* Fix `OptionsMixin` fields losing in migrations an option set back to Django's default


## v14.12.1 (2026-10-09)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.12.0...14.12.1

### Fix and enhancements

Module `django.models.mixins`:

* Save a state every state may reach without a precondition in `StateTransitionPreconditionMixin`,
  instead of failing on an assertion


## v14.12.0 (2026-09-07)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.11.5...14.12.0

### Minor compatibility breaks

* Module `multimedia.exif.equipment`: Replace the abstract `Equipement.tags` property by an abstract
  `_get_tags()` method, `tags` becoming the cached property calling it
* Module `multimedia.exif.equipment`: Restrict `Equipement.__eq__` to `Equipement` instances instead
  of anything exposing `brand` and `model`
* Module `unittest`: Rename the `InMixin.assertIn` and `assertNotIn` parameters `obj_a`/`obj_b` to
  `member`/`container` to match `unittest.TestCase`
* Module `ai.vision.face.recognize.nn4_small2`: Make the `conv2d_bn` argument `layer` required

### Features

* Replace `mypy` by `pyrefly` and type check the whole package, with no module left ignored
* Add module `compat` exposing `override` from `typing` or `typing_extensions` depending on the
  Python version
* Mark every method overriding a base class method with `@override`
* Module `argparse`: Add the `PathArg`, `MultiArg` and `RemainderArg` typed dictionaries typing the
  argument configuration combos
* Module `multimedia.ffmpeg.encode`: Add the `FFmpegStatistics` typed dictionary describing one
  parsed progress line
* Module `multimedia.ffmpeg`: Add the `MediasArg` and `MediaLike` type aliases covering every
  accepted form of the media arguments
* Module `unittest`: Add the `TaggedTest` protocol describing a test method decorated with
  `with_tags`
* Add `django-stubs` and `djangorestframework-stubs` to the `test` extra, without which the type
  check cannot see the ORM nor DRF
* Add the `django_datatable_view` extra and include it in the `all` extra
* Run `pyrefly check` in the GitHub workflow

### Fix and enhancements

* Module `rest_framework.permissions`: Import `TokenHasReadWriteScope` from
  `oauth2_provider.contrib.rest_framework`, the `ext` module having been renamed years ago
* Module `ai.vision.face.recognize.nn4_small2`: Normalize with `keras.ops.normalize`,
  `keras.backend.l2_normalize` having been removed in Keras 3
* Module `multimedia.ffmpeg.encode`: Return a `datetime` from `EncodeStatistics.get_now`, which was
  returning a formatted string
* Module `django.test.mixins`: Post through the test client in `FormWizardMixin.post_wizard_step`,
  the test case carrying no `post` method
* Module `serialization`: Guard `SmartJSONEncoderV2.default` against `bson` not being installed, as
  `SmartJSONEncoderV1` already does
* Module `validation`: Guard `valid_uuid` against `bson` being only partially importable
* Module `selenium.client`: Return a `SimpleNamespace` from `LiveClient.get` instead of a
  dynamically built class
* Module `ai.vision.utils`: Raise `ValueError` when `load_image` cannot read the image
* Module `filesystem`: Accept a `str` as well as a `Path` in `from_template` and `makedirs`
* Module `datetime`: Accept a `str` in `secs_to_time`, which already converted its value
* Drop the Django < 2.0 `django.core.urlresolvers` import fallbacks
* Bump the pinned documentation requirements
    * `cryptography` to 50.0.0
    * `djangorestframework` to 3.17.2
    * `keras` to 3.15.0
    * `pillow` to 12.3.0
    * `setuptools` to 83.0.0
    * `sqlparse` to 0.6.0


## v14.11.5 (2026-07-08)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.11.4...14.11.5

### Fix and enhancements

* Module `django.models.mixins`: Skip generated columns in `CallFieldsPreSaveMixin` so a model with
  a `GeneratedField` saves instead of failing when `pre_save` reads the uncomputed value
* Cap `pytest` below `9.0.3`: that release removed the `path` hookspec argument that `pytest-pylint`
  0.21.0 still declares, which broke test collection


## v14.11.4 (2026-06-13)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.11.3...14.11.4

### Fix and enhancements

* Module `django.core.validators`: Anchor `MD5ChecksumValidator` regex with `^...$` to prevent
  validation bypass via embedded checksums
* Module `validation`: Fix `valid_secret` regex — `=-_` was an unintended character range;
  anchor with `^...$` so trailing junk is rejected
* Module `validation`: Default `valid_uri` timeout to 60 seconds to prevent indefinite hang on
  stalled connections
* Module `network.http`: Restrict `download()` to `http`/`https` schemes; raise `ValueError` on
  others to prevent local-file reads
* Module `network.http`: Add `DEFAULT_TIMEOUT = 60` and apply it as the default across all download
  functions and `Resource`
* Module `crypto`: Use `secrets.choice` instead of `random.SystemRandom().choice` in
  `get_password_generator`
* Module `multimedia.ffmpeg.ffprobe`: Replace `xml.dom.minidom` with `defusedxml.minidom` to block
  XML entity expansion attacks; add `defusedxml` as a core dependency
* Module `decorators`: Drop `shell=True` from `disable_iptables` — it was ineffective with list-form
  commands and a latent foot-gun


## v14.11.3 (2026-06-12)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.11.2...14.11.3

### Features

* Module `logging`: Add `stream` parameter to `setup_logging` to override the console output stream


## v14.11.2 (2026-04-20)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.11.1...14.11.2

### Features

* Module `argparse`: Add `aliases` parameter to `ActionArgumentParser.add_action` to register
  additional names for the same sub-command
* Module `argparse`: Add `help` parameter to `ActionArgumentParser.add_action`; defaults to the
  first line of the function's docstring

### Fix and enhancements

* Normalize all section header comments to `# --- Name ---` 100-character format across source and
  test files


## v14.11.1 (2026-04-17)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.11.0...14.11.1

### Fix and enhancements

* Module `django.models.mixins`: Add `ClassVar` annotations to class-level attributes and explicit
  type annotations to instance variables in `__init__` methods for mypy compatibility
* Module `django.models.fields.mixins`: Add `ClassVar` annotations to `OptionsMixin` and
  `StripMixin` class-level attributes for mypy compatibility
* Module `django.models.fields.base`: Add `ClassVar` annotations to class-level attributes and
  explicit type annotations to instance variables for mypy compatibility
* Module `django.models.query.mixins`: Add `ClassVar` annotations to class-level attributes and fix
  `get_restore_or_create` return type for mypy compatibility


## v14.11.0 (2026-04-10)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.10.2...14.11.0

### Minor compatibility breaks

* Module `django.test.mixins`: Replace `num_range: range` with `min_queries: int, max_queries: int`
  in `assertNumQueriesIn`

### Fix and enhancements

* Drop Python 3.11 from CI matrix (Django 6 requires Python 3.12+); Python 3.11 remains supported on
  a best-effort basis
* Bump `requests` to 2.33.0 and `pygments` to 2.20.0


## v14.10.2 (2026-04-04)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.10.1...14.10.2

### Minor compatibility breaks

* Drop Django < 6 support — `django` optional dependency now requires `django>=6`;
  not bumped to v14.11.0 because the `save()` signature changes are required by Django 6 itself

### Fix and enhancements

* Module `django.models.mixins`: Update all `save()` overrides to keyword-only signatures for Django
  6 compatibility; add `@override` decorators
* Module `django.models.mixins`: Fix `UpdatePreconditionsMixin._do_update` for Django 6.0+
  `returning_fields` parameter
* Add `typing_extensions` as dependency for Python < 3.12 (provides `override`)
* Move pylint disables from global config to file level; add missing docstrings; rename `ex` → `exc`
  throughout


## v14.10.1 (2026-03-29)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.10.0...14.10.1

### Features

* Module `crypto`: Add `generate_rsa_key_pair` and `sign_rsa_approval_token` (RSA/PKCS1v15/SHA-256)

### Fix and enhancements

* Module `crypto`: Fix mypy type errors in `new` and `guess_algorithm`


## v14.10.0 (2026-03-22)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.9.2...14.10.0

### Minor compatibility breaks

* Module `datetime`: Replace `pytz` with `zoneinfo` (stdlib) + `tzdata`

### Features

* Module `datetime`: Add `set_default_tz` and `timedelta_to_time`
* Module `django.http`: Add `set_attachment`
* Module `django.templatetags`: Add `exif` filters and `duration` filter; add `humanize.pluralize`
  filter
* Module `humanize`: Add `pluralize`
* Module `multimedia.exif.photo`: Add `SensingMethod` (including value 0, not in spec but found in
  practice) and `WhiteBalance`

### Fix and enhancements

* Module `django.models.mixins`: Fix `UpdatePreconditionsMixin` for Django 6 `Model.NotUpdated`
* Module `filesystem`: Handle broken symlinks in `chown`

### Tests

* Add Windows CI support; skip POSIX-only tests on Windows
* Add tests for new modules and functions


## v14.9.2 (2026-03-11)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.9.1...14.9.2

### Fix and enhancements

* Migrate configuration from `.pylintrc` / `pytest.ini` to `pyproject.toml`
* Fix ruff and pylint linting violations (D-rules, N-rules, code quality)
* Apply pylint code quality improvements across Django modules
* Update copyright year to 2026 in docs

### Tests

* Expand test coverage to cover exception branches and signal handler preservation


## v14.9.1 (2026-03-08)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.9.0...14.9.1

### Fix and enhancements

* Fix Windows incompatibilities to prevent import-time crashes
* Module `filesystem`: Defer `import magic` into `file_mime()` with `ImportWarning` fallback when
  `python-magic` / `libmagic` is unavailable
* Fix linter issues


## v14.9.0 (2026-03-08)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.8.7...14.9.0

### Minor compatibility breaks

* Module `logging`: `ColorizeFilter` removed — replace with `ColorizeFormatter` (wraps a
  `Formatter`, attach to handlers instead of loggers)

### Features

* Add Sphinx-compatible docstrings to entire library
* Add type hints to all function signatures; pytoolbox is now fully typed (`py.typed`)
* Add `Final` type annotations to module-level constants
* Module `argparse`: Fix `FullPaths` action with `nargs='?'` (handle `None` values)
* Module `django.templatetags`: Make templatetags more generic and Pythonic
* Module `logging`: Replace `ColorizeFilter` with `ColorizeFormatter` for proper ANSI color support

### Fix and enhancements

* Fix Django 4+ compatibility and templatetag issues
* Fix bugs in `datetime`, `filesystem` and `subprocess` modules
* Fix mypy errors across some modules (datetime, network/smpte2022, ... still many to come)
* Fix SSH option quoting in `git` module
* Fix typo in logging `Protocol`
* Silent linter and style issues
* Merge MRs from dependabot

Tests:

* Expand test coverage; set coverage threshold to 75%
* Split monolithic Django tests into per-module files
* Fix `termcolor` tests by clearing `can_colorize` cache between tests
* Fix `test_inline` to patch `pathlib.Path.read_text` instead of `builtins.open`


## v14.8.7 (2026-03-05)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.8.6...14.8.7

### Fix and enhancements

* Module `argparse`: Fix positional arguments in `ActionArgumentParser.add_action` sub-parsers
* Module `argparse`: Add `nested` parameter to `add_action` for sub-parsers with sub-commands
* Merge MRs from dependabot


## v14.8.6 (2025-09-05)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.8.5...14.8.6

### Fix and enhancements

* Module `rest_framework.serializers`: Replace `smart_text` with `smart_str` (Django 5+ compat)
* Fix strange CI & linter issues
* Merge MR from depndabot


## v14.8.5 (2025-02-14)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.8.4...14.8.5

### Features

* Make `subprocess` Windows compatible (with some restrictions)

### Fix and enhancements

* Merge MRs from dependabot


## v14.8.4 (2024-11-09)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.8.3...14.8.4

### Features

* Module `multimedia.exif`: Rework it (better typing, None instead of 0, ...)
* Module `multimedia.exif`: Cover it with tests (still some more are welcome)
* Class `multimedia.exif.Metadata`: Convert path to string to fix issues with Gexiv2

### Fix and enhancements

* Integrate latest pylintrc
* Fix various linter issues


## v14.8.3 (2024-06-20)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.8.2...14.8.3

### Features

* Make `filesystem` Windows compatible (with some restrictions)

### Fix and enhancements

* Add `.flake8` configuration
* Merge MR from dependabot


## v14.8.2 (2024-04-03)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.8.1...14.8.2

### Features

* Add TypeAlias `git.RefKind` and use it
* Add function `logging.reset_logger` and use it

### Fix and enhancements

* Keep `git` / `subprocess` log records separated
* Prevent a strange issue when reloading logging module


## v14.8.1 (2024-04-02)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.8.0...14.8.1

### Migrations

* Replace your calls to `argparse.set_columns` by `console.set_columns`
* Replace your calls to `argparse.HelpArgumentParser` by `argparse.ArgumentParser`
* Replace your calls to `filesystem.recursive_copy` by `filesystem.copy_recursive`
* Replace your calls to `subprocess.git_clone_or_pull` by `git.clone_or_pull`
* Replace your calls to `subprocess.ssh` by `ssh.ssh`

### Features

* Prevent `pytoolbox` logged events being output to `sys.stderr` by registering a `NullHandler`
* Add class `argparse.ChainAction` (argument parsing action)
* Add function `argparse.separator` (argument parsing type)
* Add function `arpgarse.env_default` (utility function)
* Add convenient constants `DIRECTORY_ARGS`, `FILE_ARG`, `REMAINDER_ARG` and `MULTI_ARG()`
  (`arpgarse` module)
* Add class `argparse.ArgumentParser` (renamed from `argparse.HelpArgumentParser`)
* Add class `argparse.ActionArgumentParser`
* Add TypeAlias `Color`
* Expose `arpgarse.{ArgumentTypeError,Namespace}` to be convenient (`import argparse` not required)
* Decorator `decorators.deprecated` now accept a `guideline` argument (default to `''`)
* Expose `logging.{CRITICAL, ..., NOTSET}`, `logging.{Logger, LogRecord}` to be convenient
  (`import logging` not required)
* Add TypedDict `subprocess.CallResult` and use it to type hint functions response (added
  `exception` key)
* Function `subprocess.cmd`: Now logging to `pytoolbox.subprocess.cmd.<binary>` unless log is
  defined
* Function `subprocess.cmd`: Log can be a function, a `Logger` or a `str`. `None` will be mapped to
  default behavior

### Fix and enhancements

* Favor `type(obj)` over `obj.__class__`
* Class `exceptions.MessageMixin`: Now show missing attributes (attributes can be properties too)
* Class `exceptions.CalledProcessError`: Add property `cmd_short` and prevent exposing sensitive
  data in `__str__` or `__repr__`
* Fix calls to `yaml.dump` (as its now `ruamel.yaml`)
* Various improvements such as type hints, documentation, tests


## v14.8.0 (2024-03-25)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.7.0...14.8.0

### Minor compatibility breaks

* Replace `subprocess.CalledProcessError` by `exceptions.CalledProcessError`
* Rename function `subprocess.git_clone_or_pull` to `ssh.clone_or_pull` (keep a deprecated alias)
* Rename function `subprocess.ssh` to `ssh.ssh` (keep a deprecated alias)
* Rename TypeAlias `subprocess.LoggerType` to `logging.LoggerType`

### Migrations

* Replace your usage of `subprocess.CalledProcessError` by `exceptions.CalledProcessError`
* Replace your calls to `subprocess.git_clone_or_pull` by `ssh.clone_or_pull`
* Replace your calls to `subprocess.ssh` by `ssh.ssh`

### Features

* Add module `git`
* Add module `ssh`
* Add class `exceptions.CalledProcessError`
* Add class `exceptions.DuplicateGitTagError`
* Add class `exceptions.GitReferenceError`
* Add class `exceptions.RegexMatchGroupNotFoundError`
* Add class `exceptions.SSHAgentConnectionError`
* Add class `exceptions.SSHAgentLoadingKeyError`
* Add class `exceptions.SSHAgentParsingError`
* Add function `logging.get_logger`
* Add Protocol `logging.BasicLggerFunc`
* Add class `logging.BasicFuncLogger`
* Add function `regex.group_replace`
* Add TypeAlias `serialization.YamlDataTypes`
* Add function `serialization.get_yaml`
* Add function `serialization.to_yaml`
* Add decorator `unittest.skip_if_missing`

### Fix and enhancements

* Module `subprocess`: Now log defaulting to module's log
* Implement `__repr__` for exception classes
* Replace `pyyaml` by `ruamel.yaml`
* Cover `regex.Match` with tests
* Test code with `ruff`


## v14.7.0 (2024-03-22)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.6.0...14.7.0

### Minor compatibility breaks

* Drop Python 3.9 & 3.10 compatibility
* Favor `pathlib.Path` over `str`:
    * Returning `pathlib.Path` when its a path ...
    * Not accepting
* Force named arguments when it makes sense (`mypy` should help you with this)
* Drop `is_path` argument, instead check if its an instance of `pathlib.Path`:
    * Function `filesystem.from_template`
    * Function `filesystem.get_bytes`
* Rename argument `format` to `fmt` to fix a linter issue:
    * Function `datetime.datetime_now`
    * Function `datetime.datetime_to_str`
    * Function `datetime.str_to_datetime`
* Method `module.All.diff`: Drop argument `to_type`
* Function `network.http.download_ext_multi`: Argument `resources` must now be an iterable of
  `Resource`
* Functions `validation.valid_*`: Do not accept `None` anymore
* Rename function `filesystem.recursive_copy` to `filesystem.copy_recursive` (keep a deprecated
  alias)

### Deprecations

* Replace your calls to `filesystem.copy_recursive` by `filesystem.recursive_copy`

### Features

* Type hint a massive portion of code (and import annotations from __future__)!
* Ensure Python 3.11 & 3.12 compatibility
* Add optional MongoDB feature (`mongodb` extra)
* Add class `argparse.Namespace`
* Add context manager `filesystem.chdir`
* Add Protocol `filesystem.CopyProgressCallback`
* Add Protocol `filesystem.TemplateHookFunc`
* Add dataclass `network.http.Resource`
* Add Protocol `network.http.SingleProgressCallback`
* Add Protocol `network.http.MultiProgressCallback`
* Add TypeAlias `subprocess.CallArgType`
* Add TypeAlias `subprocess.CallArgsType`
* Add TypeAlias `subprocess.LoggerType`
* Add TypeAlias `types.GenericType`

### Fix and enhancements

* Add explicit named arguments `recursive`, `top_down`, `on_error`, `follow_symlinks`:
    * Function `filesystem.chown`
    * Function `filesystem.find_recursive`
* Add explicit named arguments related to `requests.get`:
    * Function `network.http.download_ext`
    * Function `network.http.iter_download_core`
    * Function `network.http.iter_download_to_file`
* Module `multimedia.ffmpeg`: Enhance it and make it compatible with ffmpeg 6.1 (See commit
  d026afdbbe86becbccb3c75d2a1830052834cd0a)
* Function `filesystem.copy_recursive`: Cover it with tests (See commit
  f4d5bd11992525d9fe08c56c668c254e7093f30d)
* Class `network.smpte2022.base`: Make it Python 3.9+ compatible (by Július Milan
  <julius.milan.22@gmail.com>)
* Class `types.StrongTypedMixin`: Make it compatible with future style annotations
* Module `multimedia.ffmpeg.miscellaneous`: Consolidate code (move common attributes to the parent
  class)
* Class `multimedia.ffmpeg.miscellaneous.Media`: Refactor it ()
* Refresh `__all__` and don't use magic when not necessary
* Switch from Travis CI to GitHub Actions
* Rework imports (drop multiple-imports *style*)
* Fix various linter issues
* Update `AUTHORS.md`


## v14.6.0 (2023-08-15)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.5.1...14.6.0

### Minor comptability breaks

* Functions `humanize.natural*`: Rename `format` arguments to `fmt`

### Features

* Module `humanize`: Add functions `parse_*`

### Fix and enhancements

* Ensure Python 3.11 compatibility
* Explain how to bother with GExiv2
* Add more type hints (especially `humanize` and `multimedia.exif`)
* Add `PyGObject` to requirements for `imaging` feature


## v14.5.1 (2023-06-08)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.5.0...14.5.1

### Fix and enhancements

* Make code compatible with legacy versions of `packaging`


## v14.5.0 (2023-06-07)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.4.0...14.5.0

### Minor compatibility breaks

* Bye bye Django 3 and less

### Features

* Make code compatible with Django 4+

### Fix and enhancements

* Usage of `super()` magic
* Upgrade testing stack especially pylint with its dozen tests
* Apply recommendations from linters (or silent it...)
* Convert Changelog and Authors in Markdown


## v14.4.0 (2022-12-09)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.3.0...14.4.0

### Minor compatibility breaks

* Replace `comparison.parse_version` by `comparison.try_parse_version` with a fallback behavior

### Features

* Add function `humanize.naturalweight`
* Add function `console.toggle_colors`
* Module `comparison`: Add `unified_diff`, `compare_versions` and `satisfy_version_constraints`


## Fix and enhancements

* Compatibility with latest Django releases
* Compatibility with latest `packaging` module (`LegacyVersion` was dropped)


## v14.3.0 (2022-09-09)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.2.0...14.3.0

### Minor compatibility breaks

* Drop Python 3.7 & 3.8 compatibility
* Drop `logging` extra (`termcolor` is now installed by default)

### Features

* Add [types.merge_annotations` class decorator
* Module `comparison`: Add `unified_diff`, `compare_versions` and `satisfy_version_constraints`


## v14.2.0 (2022-06-10)

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.1.0...14.2.0

### Minor compatibility breaks

* Drop Python 3.6 compatibility
* Function `filesystem.from_template`: Make Jinja2 template strict with undefined values
* Module `argparse`: Return `pathlib.Path` instead of `str` (See commit
  6acf8d13e2739a6e564b325bc035e33676c9ff07)

### Features

* Add some type hints (more to come)


## Fix and enhancements

* Convert some FIXMEs to TODOs
* Ensure Python 3.10 compatibility
* Fix many linter issues


## v14.1.0

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.0.2...14.1.0

### Minor compatibility breaks

* Module `dango.models.fields`: Apply `NullifyMixin` to `StripCharField` and `StripTextField`

### Features

* Module `django.models.fields`: Add `NullifyMixin`, `CharField` and `TextField`


## Fix and enhancements

* Module `django.signals`: Fix `strip_strings_and_validate_model` not importable from
  `django.signals`
* Module `django.models.fields`: Fix `StripMixin` not fair play with inheritance


## v14.0.2

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.0.1...14.0.2


## Fix and enhancements

* Fix Django deprecation warning (`ugettext_lazy` -> `gettext_lazy`)


## v14.0.1

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/14.0.0...14.0.1


## Fix and enhancements

* Function `filesystem.from_template`: Add directories optional argument
* Fix Keras imports (because they changed)
* Fix newer pylint errors


## v14.0.0

Diff: https://github.com/davidfischer-ch/pytoolbox/compare/13.5.0...14.0.0


## Major compatibility breaks

* Drop Python 2.7 - 3.5 compatibility
* Drop module `encoding`
* Drop module `mongo`
* Drop function `network.http.get_request_data`
* Drop function `unittest.{mock_cmd,runtests}` (and dependency to nose)
* Remove unused arguments on some functions

### Minor compatibility breaks

* Function `multimedia.exif.brand.Brand.clean`: Raise `exceptions.InvalidBrandError`

### Features

* Rewrite code in Python 3 thanks to 2to3 and a lot of edits
* Rewrite tests in Python 3 and with pytest in replacement to unittest (and nose)
* Seamlessly download tests assets (small.mp4, ffmpeg, ffprobe) from S3
* Test on recent Python releases from 3.6 to 3.8 (3.9 will come next)
* Temporarily removed PyPy 3.6 from test matrix due to `tensorflow` (work in progress)


## Fix and enhancements

* setup.py an extra `all` one can install with pip install `.[all]`
* Separate requirements in three major groups: features, test and docs
* Make some functions compatible with `pathlib.Path` (work in progress)
* Check code quality with pylint and flake8 (they are top notch)
* Remove doctests boilerplate code and make them more robust
* Fix deprecation issues by reimplementing some functions
* Fix code smells and silent irrelevant warnings
* Update Travis CI configuration: Define distribution, update script, ...
* Generate documentation with `python setup.py docs`


## v13.5.0

### Minor compatibility breaks

* Class `multimedia.exif.miscellaneous.VideoStream`: Rename rotate to rotation


## Fix and enhancements

* Module `multimedia.exif`: Add Tamron brand


## v13.4.0

### Minor compatibility breaks

* Drop Python 2.6 + Python 3.2 support (remove from Travis CI build)
* Module `multimedia.ffmpeg`: Allow to pass input options (encoding)


## Fix and enhancements

* Module `multimedia.ffmpeg`: Refresh metadata classes
* Class `multimedia.exif.Metadata`: Allow to define path to save EXIF metadata


## v13.3.5


## Fix and enhancements

* Module `django`: Django 2.0 compatibility
* Module `filesystem`: Windows compatbility
* Class `django.models.fields.URLField`: Set max_length to 8000 by default
* Class `django.models.fields.\*`: Use `OptionsMixin` on all fields
* Add `requests` to requirements


## v13.3.0


## Fix and enhancements

* Function `filesystem.file_mime`: Convert to unicode only if required.

### Features

* Add module `pandas`


## v13.2.0


## Fix and enhancements

* Module `multimedia.exif`: Add Huawei.

### Features

* Add function `console.shell`


## v13.1.3


## Fix and enhancements

* Module `mutlimedia.exif`: Make classes swappable + importable from exif module.
* Module `smpte2022`: Fixed wraparound sequence number calculations for RTP and FEC.

Thanks to \@TobbeEdgeware!


## v13.1.1

### Minor compatibility breaks

* Function `serialization.object_to_dict`: Rely almost only on schema to produce output structure
  (hint: use list in schema)


## Fix and enhancements

* Function `collections.swap_dict_of_values`: Implement simple key-value swap.


## v13.0.4


## Fix and enhancements

* Function `aws.s3.remove_objects`: Add callback argument to make it more flexible.
* Function `multimedia.image.remove_transparency`: Enhance code (remove `force_rgb arg` from
  13.0.2).
* Function `serialization.object_to_dict`: Add `iterable_callback` to customize container type of
  iterables.


## v13.0.0


## Compatibility breaks

* Remove fake bson's `ObjectId` (`private` module) when library not available.
* Function `filesystem.find_recursive` is now matching patterns against the whole path.
* Function `aws.s3.list_objects`: Handle multiple patterns like `filesystem.find_recursive`.
* Function `aws.s3.remove_objects`: Handle multiple patterns like `filesystem.find_recursive`.

### Features

* Add function `filesystem.to_user_id`
* Add function `filesystem.to_group_id`
* Add function `regex.from_path_patterns`


## Fix and enhancements

* Replace relative imports of `len(.) > 1` by absolute imports


## v12.2.3

### Features

* Add module `aws.s3`


## v12.1.2


## Compatibility breaks

* Remove `object_to_dict` and `object_to_dictV2`
* Rename `object_to_dictV3` to `object_to_dict`


## Fix and enhancements

* Move AI data to S3 (own account).
* Function `serialization.object_to_dict`: Also authorize to tweak obj (not only schema).
* Function `serialization.object_to_dict`: Also add depth information.
* Function `serialization.to_file`: Fix `to_file` not using `makedirs` properly


## v11.10.0


## Fix and enhancements

* Fix PEP-8 issue
* Class `django.models.fields.base.MoneyField`: Make decimal_places tweakable

### Features

* Add class `django.models.fields.mixins.LowercaseMixin`
* Add function `serialization.object_to_dictV3`


## v11.9.1


## Fix and enhancements

* Set line size to 100 chars and cleanup code
* Fix Travis build (remove `django` modules when testing)
* Always install pillow when installing with -e imaging
* Update README to reflect newer options
* Class `multimedia.exif.brand.Brand`: Add more brands
* Class `multimedia.exif.image.Orientation`: Use standard Enum, or object if not available

### Features

* Add module `ai`


## v11.8.6

### Fixes and enhancements

* Add `functions multimedia.image.PIL.{apply,get}_orientation`
* Add constant `ORIENTATION_TO_ROTATION` to `multimedia.exif.image.Image`
* Make function `multimedia.image.PIL.apply_orientation` more generic
* Make function `multimedia.image.PIL.apply_orientation` defaulting to nothing if orientation is
  crazy
* Make function `multimedia.image.PIL.get_orientation` more robust
* Class `exceptions.MessageMixin`: Fix pickle recursion error

### Features

* Add module `multimedia.image.PIL`
* Add function `types.merge_base_attribute`


## v11.7.6

### Minor compatibility breaks

* Remove jinja2 from packages installed by default

### Fixes and enhancements

* Support more Python versions (3.5, 3.6)
* Function `filesystem.makedirs`: Add parent argument
* Module `logging`: Update logging color scheme + make it overridable
* Module django.templatetags:
    * Implement `TEMPLATE_STRING_IF_INVALID` for Django \>= 1.8
    * Implement `include_is_allowed` for Django \>= 1.10
* `Class multimedia.exif.Metadata`: Can also read EXIF metadata from buffer
* Function `argparse.password`: Add it


## v11.7.1

### Minor compatibility breaks

* Remove unnecessary dependencies + put some as extra

### Fixes and enhancements

* Module `filesystem`: Add `walk_kwargs` to some functions
* Function `logging.setup_logging`: make possible to setup an instance of logger


## v11.6.4

### Fixes and enhancements

* Module `argparse`: Set columns to a value or auto-detected
* Module `exif`: Fix orientation is not value from Orientation
* Module `smpte2022`: Various fixes by @AbdulTheProgrammer
* Enhance function `logging.setup_logging`:
    * Add optional colorized mode
    * Always setup log level and return logger
* Enhance module `multimedia.exif`:
    * Add optional orientation override
    * Add rotation property based on orientation
    * Add rewrite method to fix issues with exif tags
    * Allow to specify gexiv2 version
* Use iteritems because its still a Python 2 (and 3) library


## v11.6.0

### Fixes and enhancements

* Add method `get_frames_md5_checksum` to `FFmpeg` class
* Update exif brands

### Features

* Support Python 3.6
* Add function `itertools.chunk`


## v11.5.4

### Fixes and enhancements

* Fix syntax error in `multimedia.exif.lens` at line 22
* Prevent `AppRegistryNotReady` when importing `django.models.utils`
* Add `{pre,post}_func` arguments to `filesystem.from_template`
* Function `filesystem.from_template`: Make destination optional + allow to set template to content

### Features

* Add function `crypto.get_password_generator`


## v11.5.0

### Fixes and enhancements

* Improve code quality
* Remove `try_` prefix from `filesystem` functions (retro compat: `try_` functions still defined)


## v11.4.3

### Features

* Add constant `encoding.integer_types`
* Add function `subprocess.su`
* Add function `types.get_arguments_names`

### Fixes and enhancements

* Add bare argument to `subprocess.git_clone_or_pull`


## v11.4.0

### Features

* Add module `linux`
* Add module `setuptools`


## v11.2.0

### Features

* Add classes `types.Echo{Object,Dict}`
* Add classes `argparse.Help{ArgumentParser,Formatter}`

### Fixes and enhancements

* Add docstrings and fix doctests
* Fix `django.forms.utils.get_instance`
* Update `FromPrivateKeyMixin` to fix call to fail with recent DRF


## v11.1.0

### Minor compatibility breaks

* Update `git_clone_or_pull` to full clone by default

### Features

* Add module `network.url`
* Add mixin `django.forms.mixins.CreatedByMixin`
* Add mixin `django.forms.mixins.StaffOnlyFieldsMixin`

### Fixes and enhancements

* Add/fix docstrings and unit-tests
* Use `xrange` and `iter{items,keys,values}` under Python 2
* Replace `nose.tools` by `pytoolbox.unittest.asserts`
* Make `RequestMixin` more transparent
* `network.http.download_ext`: Pass `kwargs` to `iter_download_to_file`
* `django.views.mixins.AddRequestToFormKwargsMixin`: Check form "handles" request as `kwarg` based
  on its class


## v11.0.0


## Compatibility breaks

* Remove ming module to cleanup build
* Remove `django.models.mixins.PublishedMixin` (not generic enough neither powerful enough)

### Minor compatibility breaks

* Prefer path over filename (arguments convention)
* Replace `MapUniqueTogetherMixin` + `MapUniqueTogetherIntegrityErrorToValidationErrorMixin` by
  `BetterUniquenessErrorsMixin`.
* Move `CancellableDeleteView` to `django.views.base`

### Features

* Generate documentation and publish on readthedocs.org
* Add mixin `django.models.mixins.BetterUniquenessErrorsMixin`

### Fixes and enhancements

* Add/fix docstrings
* Update modules headers
* Make `django.views.mixins.ValidationErrorsMixin` more "generic"
* Too many to be listed here, https://github.com/davidfischer-ch/pytoolbox/compare/10.4.0...11.0.0


## v10.4.0

### Features

* Add module `django.models.metaclass`
* Add module `django.views.utils`
* Add module `enum`
* Add modules in `multimedia.exif`:
    * `brand`
    * `camera`
    * `equipement`
    * `image`
    * `lens`
    * `photo`
    * `tag`
* Add module `rest_framework.metadata.mixins`
* Add mixin `django.models.mixins.PublicMetaMixin`
* Add decorator `decorators.cached_property`
* Add decorator `decorators.hybridmethod`
* Add functions in `django.models.utils`:
    * `get_related_manager`
    * `get_related_model`
    * `try_get_field`
* Add function `types.get_properties`

### Fixes and enhancements

* Handle 24h+ hour format in `datetime.str_to_datetime`
* Module `django.forms.utils` imports from `django.forms.utils` module
* Fix `ReloadMixin` popping update_fields!
* Refactor class `multimedia.exif.metadata.Metadata` (use newest classes)
* Split module `multimedia.ffmpeg`
* Fix `ffmpeg`'s' `mock` class


## v10.3.0


## Compatibility breaks

* Remove module `rest_framework.v2`
* Refactor (optimize) `unittest.FilterByTagsMixin`

### Minor compatibility breaks

* Rename module `exception` to `exceptions`
* Rename module `rest_framework.v3` to `rest_framework`
* Rename some attributes of `multimedia.ffmpeg` classes

### Features

* Add many modules:
    * `atlassian`
    * `itertools`
    * `module` (yes!)
    * `selenium`
    * `signals`
    * `states`
    * `string`
    * `voluptuous`
* Add class `argparse.Range`
* Add function `argparse.multiple`
* Add function `collections.{merge_dicts, swap_dict_of_values}`
* Add decorator `decorators.run_once`
* Add modules and mixins in `django\*` module
* Add value `encoding.binary_type`
* Add function `humanize.naturalfrequency`
* Add function `types.isiterable`
* Add classes `types.{DummyObject,MissingType}`
* Add object `types.Missing instance of MissingType`
* Add mixins `unittest.{InMixin,InspectMixin}`
* Add class `unittest.Asserts`
* Add object `unittest.asserts`

### Fixes and enhancements

* Countless fixes and enhancements
* Follow `os.path` import best practices
* Make `multimedia.ffmpeg` private functions public


## v10.2.0


## Compatibility breaks

* Add `EncodeStatistics` and refactor `FFmpeg.encode()`

### Minor compatibility breaks

* Merge `django.template` tags & filters into 1 file
* Split `FFmpeg` class to `FFmpeg` + `FFprobe` classes

### Features

* Add module `django.exceptions`
* Add `static_abspath` Django template tag
* Add class `django.forms.mixins.EnctypeMixin`
* Add class `django.models.mixins.AlwaysUpdateFieldsMixin`
* Add class `django.models.mixins.AutoForceInsertMixin`
* Add class `django.models.mixins.AutoUpdateFieldsMixin`
* Add class `django.models.mixins.MapUniqueTogetherIntegrityErrorToValidationErrorMixin`
* Add class `django.models.mixins.RelatedModelMixin`
* Add class `django.models.mixins.UpdatePreconditionsMixin`
* Add class `django.storage.ExpressTemporaryFileMixin`
* Add class `django.test.mixins.FormWizardMixin`
* Add class `django.views.mixins.InitialMixin`
* Add class `logging.ColorizeFilter`
* Add function `collections.flatten_dict`
* Add function `datetime.multiply_time`

### Fixes and enhancements

* Avoid hardcoding `\n`
* Module `console`: Write to given stream
* Module `datetime`: Make API more consistent
* Module `multimedia.ffmpeg`:
    * Split `FFmpeg` class in `FFmpeg` and `FFprobe`
    * Add `EncodeState` & `EncodeStatistics` classes
    * Do some analysis before launching `ffmpeg` subprocess
    * Fix progress if sub-clipping
    * Improve handling of `media` argument
    * Miscellaneous improvements
* Module `subprocess`: Import Popen from psutil if available
* Refactor function `django.signals.create_site`


## v10.0.0


## Compatibility breaks

* Method `multimedia.ffmpeg.FFmpeg.encode` always yields at start

### Features

* Add some mixins in `rest_framework.v*.views.mixins`

### Fixes and enhancements

* Add class `multimedia.ffmpeg.EncodingState`


## v9.7.2

### Minor compatibility breaks

* Function `filesystem.get_bytes` returns a generator
* Rename all functions with `_to_` instead of `2` (e.g. `str2time` -> `str_to_time`)
* Rename some methods of the class `ffmpeg.FFmpeg`
* Change signature of `console` module's functions

### Features

* Add module `comparison`
* Add module `regex`
* Add module `types`
* Add class `filesystem.TempStorage`
* Add function `exception.get_exception_with_traceback`
* Add function `humanize.natural_int_key`
* Add function `console.progress_bar`

### Fixes and enhancements

* Add `streams` methods to `ffmpeg.FFmpeg`
* Improve `ffmpeg` module (add `Media` class for inputs/outputs)
* Improve `network.http.download_ext` (Can download in chunks + progress callback)
* Improve `filesystem.get_bytes` + `crypto.*` to read a file in chunks (if `chunk_size` is set)


## v9.4.2

### Features

* Add module `humanize`
* Add module `django.models.query.mixins`
* Add module `django.test.runner.mixins`

### Fixes and enhancements

* Add `__all__` to make the API explicit
* Add method `get_media_framerate` to `FFmpeg` class
* Add module `private` (with `_parse_kwargs_string`)
* `network` module: Cleaner usage of `string.format()`
* Refactor module `humanize` + add `naturalfilesize`
* Improve `humanize` functions to handle `[0-1]` range + big numbers


## v9.3.0-beta


## Compatibility breaks

* Refactor `multimedia` modules
* Rename module `django.templatetags.pytoolbox_tags` to `_filters`

### Minor compatibility breaks

* Rename `django.forms` -> `django.forms.mixins`
* Rename `django.views` -> `django.views.mixins`

### Features

* Add module `django.templatetags.pytoolbox_tags`
* Add module `multimedia.exif`
* Add some `django mixins`

### Fixes and enhancements

* Fix unicode handling
* Function `datetime.total_seconds` now accept instance of `timedelta`
* Function `filesystem.from_template` can now use jinja2 to generate the content
* `timedelta` & `to_filesize` Django template filters now handle empty string input
* Add argument `create_out_directory` to method `multimedia.ffmpeg.FFmpeg.encode`
* Fix `multimedia.ffmpeg.FFmpeg.encode`: Create output directory before the subprocess
* Improve `multimedia.ffmpeg.FFmpeg.encode`: Handle process missing + simplify mocking


## v8.6.1-beta

### Fixes and enhancements

* Add function `multimedia.ffmpeg.get_subprocess`


## v8.6.0-beta

### Minor compatibility breaks

* Rename module `django.models` -> `django.models.mixins`

### Features

* Add module `django.models.fields`
* Add class `validation.CleanAttributesMixin`
* Add class `validation.StrongTypedMixin`
* Add class `django.forms.RequestMixin`
* Add class `django.views.AddRequestToFormKwargsMixin`
* Add class `django.views.LoggedCookieMixin`
* Add class `unittest.AwareTearDownMixin`
* Add function `subprocess.git_add_submodule`
* Add function `network.http.download_ext`
* Add function `datetime.parts_to_time`

### Fixes and enhancements

* Add some classes in module `exception`
* Add module `django.urls` with utility regular expressions
* Improve `crypto.githash` to handle reading data from a file
* Fix `SaveInstanceFilesMixin` (use .pk instead of .id)
* Improve `datetime.str2time` to handle microseconds
* Improve `filesystem.try_remove` to handle directories (when `recursive=True`)
* Improve `multimedia.ffprobe.get_media_duration` (return None in case of error)
* `StrongTypedMixin`: Allow setting arg to the default value (if set)
* Split `HelpTextToPlaceholderMixin` logic to allow modify behavior by inheritance
* Fix `multimedia.ffmpeg.encode` (convert default_in_duration to time)
* Fix `multimedia.ffmpeg.encode` (may return None - out_duration)
* Fix `multimedia.ffmpeg.encode` (skip broken out duration)
* Improve `multimedia.ffprobe.get_media_duration` to handle media info dict


## v8.0.0-beta


## Compatibility breaks

* Move `ffmpeg` and `x264` modules into `multimedia`
* Replace unreliable `ffmpeg.get_media_*` functions by `multimedia.ffprobe.get_media_*`

### Features

* Add module `multimedia.ffprobe`
* Add function `datetime.str2time`


## v7.1.17-beta


## Compatibility breaks

* Store command line arguments in `args` attribute, do not update `__dict__` of the instance.

### Features

* Add module `argparse`

### Fixes and enhancements

* Add function `argparse.is_file`
* Add `cleanup` argument to `juju.boostrap`
* Add docstring to function `juju.ensure_num_units`
* Add `get_unit_public_address` + `properties` methods to class `juju.Environment` (thanks @smarter)
* Add args and namespace kwargs to `juju.DeploymentScenario.__init__` to allow bypassing `sys.arv`
* Fix various bugs of `juju` module + various updates according to juju 1.18
* Fix `subprocess.rsync`
* Fix `crypto.githash`
* Fix handling of juju bootstrap error message in Python 3
* Default to something if key is missing in stats (x264.encode)
* Use sudo with juju status (to work around https://bugs.launchpad.net/juju-core/+bug/1237259)
* Add timeout to valid_uri


## v6.6.0-beta


## Compatibility breaks

* Improve errors and time-outs handling in `juju` module (for the best)
* Move socket & twisted fec generators to `pytoolbox_bin`

### Minor compatibility breaks

* Remove deprecated `flask.get_request_data` (replaced by `network.http.get_requests_data`)
* `SmartJSONEncoderV2` now filter the class attributes
* Fix `SmartJSONEncoderV2`!

### Features

* Add module `decorators`
* Add module `django.utils`
* Add module `x264`
* Add function `datetime.secs_to_time`
* Add function `datetime.time_ratio`
* Add function `ffmpeg.get_media_resolution`
* Add function `mongo.mongo_do`
* Add function `network.http.download`
* Add function `subprocess.git_clone_or_pull`

### Fixes and enhancements

* Fix `test_ensure_num_units`, `str2datetime`
* Fix computation of `FecReceiver.lostogram`
* Fix usage of `time_ratio` by `ffmpeg` and `x264` modules
* Use renamed IP class (previously `IPAddress`) fallback import to `IPAddress`
* Accept None to leave owner or group unchanged (`filesystem.chown`)
* Set default time-outs to None and update juju module (fixes)
* Add some arguments to `recursive_copy` and `rsync`
* Append sudo to juju bootstrap
* Add `juju.Environment.wait_unit`
* Improve `ffmpeg` module


## v5.6.3-beta

### Fixes and enhancements

* Add timeout argument to `cmd()`
* Remove symlink first, to avoid boring exceptions
* Add timeout to juju status !


## v5.6.0-beta

### Features

* Add function `validation.valid_int()`

### Fixes and enhancements

* Add constants to `juju` module
* Juju bootstrap will print time as int
* Add `makedirs` argument to some methods of the objects of `serialization`
* Add user argument to function `subprocess.cmd`
* Add path argument to `subprocess.make`
* Add extra_args (list) to function `subprocess.rsync`
* Fix `juju`, `serialization`, `subprocess` modules, update tests
* Function subprocess.cmd : Handle `logging.Logger` as log, improve docstring, add retry loop
* Upgrade `relation_` methods


## v5.5.0-beta

### Minor compatibility breaks

* Move all django template tags into module `pytooblox_tags`
* Move `juju` functions to the `Environment` class

### Features

* Add `console.choice()` (by kyouko-taiga)
* Add function `serialization.to_file` and use it to improve `PickeableObject` and `JsoneableObject`
  write methods.

### Fixes and enhancements

* Add missing MANIFEST.in
* Add new django-related modules
* Add some django mixins + template tags
* Make class `django.models.GoogleMapsMixin` more generic
* Add cli_output argument to `subprocess.cmd`
* Add size_only argument to `subprocess.rsync`
* Do not add hashlib to requirements if already part of the stdlib
* Fix headers + rest markup + update title
* Enhance function `ffmpeg.encode`
* Call log more often


## v5.4.19-beta

### Deprecated

* `flask.get_request_data` replaced by `network.http.get_request_data`

### Minor compatibility breaks

* Split `django` module into submodules
* Rename `SmartModel` to `AbsoluteUrlMixin`

### Features

* Embed `smpte2022lib`
* Add entry points (`socket-fec-generator` + ` twisted-fec-generator`)
* Add commit and release scripts to make it more securely (run tests before, check sphinx ...)
* Add module `network.http` and classes `juju.SimulatedUnit(s)`
* Add module `django.templatetags` with getattribute function
* Add class `django.models.SaveInstanceFilesMixin`
* Add function `django.forms.update_widget_attributes`

### Fixes and enhancements

* Lighter list of dependencies
* Add `--extra-...` flags to install dependencies for the extra features/modules.
* Filter packages to avoid installing tests module !
* Fix `setup.py` to avoid removing tests from packages list if it did not exist.
* Add kwargs to `serialization.object2json` -> `json.dumps`
* `map_marker` : Convert to unicode sooner (to handle special field class)
* `django.forms.SmartModelForm` : Attributes & replacement class applied depending of the form
  field's class
* Add fill option to `collections.pygal_deque.list()`
* Replace range by xrange, values by itervalues, ...
* Handle `datetime.date` class (function `datetime.dateime2epoch`)
* Add suffix parameter to `AbsoluteUrlMixin.get_absolute_url`
* Ensure import from future of great things
* Fix docstrings

Example usage:

```
sudo python setup.py install --help
sudo python setup.py install --extra-flask
```


## v5.0.0-beta


## Compatibility breaks

* Remove `py_` prefix of all modules & paths
* Change license (GNU GPLv3 -> EUPL 1.1)

### Features

* Add module `mongo`

### Fixes and enhancements

* Use absolute imports
* Update classifiers
* Update README.rst


## v4.8.7-beta

### Minor compatibility breaks

* Rename `duration2secs` -> `total_seconds`
* Rename `get_request_json` -> `get_request_data`

### Features

* Python 3 support
* Add module `py_collections`
* Add module `py_django`
* Add function `json_response2dict`
* Add function `make`
* Add function `ssh`
* Greatly improve module `py_juju`
* Greatly improve module `py_serialization`

### Fixes and enhancements

* Update README.rst
* Update function `get_request_data`
* Update function `map_exceptions`
* Update function `runtests`
* Update `setup.py`


## v4.0.0-beta


## Compatibility breaks

* Greatly improve module `py_serialization`

### Features

* Greatly improve module `py_juju`
* Add class `TimeoutError`
* Add function `print_error`

### Fixes and enhancements

* Fix `setup.py`
* Update `cmd`
* Update `rsync`


## v3.10.7-beta


## Compatibility breaks

* Rename module `py_mock` -> `py_unittest`
* Remove function `unicode_csv_reader`

### Features

* Add module `py_console`
* Add module `py_unicode`
* Add module and function `runtests`
* Add class `JsoneableObject`
* Add function `assert_raises_item`
* Add function `valid_uri`
* Add function `validate_list`
* Greatly improve module `py_juju`
* Greatly improve setup and unit-testing

### Fixes and enhancements

* Fix shebangs
* Handle unicode
* Use new string formatting
* Update function map_exceptions
* Add kwargs to functions of module `py_subprocess`
