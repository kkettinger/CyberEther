project('no-os', 'c', version: '0bba46e')

# Provides the AD936x (ADI no-OS) driver sources consumed by libbladeRF.
#
# Mirrors bladeRF's host/common/thirdparty/ad936x/CMakeLists.txt: the needed
# files are copied out of ad9361/sw into the build directory and Nuand's
# modifications are applied on top with `patch -p3` (the patch set ships with
# the bladeRF tree; a copy lives in patches/). The sources are exported
# through `sources:` so they get compiled by the consumer, where the
# bladeRF platform headers (config.h, platform.h) are available.

patch_prog = find_program('patch', required: true)

ad9361_files = [
    'ad9361.c',
    'ad9361.h',
    'ad9361_api.c',
    'ad9361_api.h',
    'ad9361_conv.c',
    'common.h',
    'util.c',
    'util.h',
]

ad9361_sources = []
foreach f : ad9361_files
    ad9361_sources += configure_file(
        input: 'ad9361' / 'sw' / f,
        output: f,
        copy: true,
    )
endforeach

nuand_patches = [
    '0001-0bba46e-nuand-modifications.patch',
    '0002-0bba46e-pr-561.patch',
    '0003-0bba46e-pr-573.patch',
    '0004-0bba46e-pr-598.patch',
    '0005-0bba46e-rm-ad9361_parse_fir.patch',
    '0006-0bba46e-compilefix.patch',
]

foreach p : nuand_patches
    run_command(
        patch_prog,
        '-p3',
        '--batch',
        '--directory', meson.current_build_dir(),
        '--input', meson.current_source_dir() / 'patches' / p,
        check: true,
    )
endforeach

no_os_dep = declare_dependency(
    sources: ad9361_sources,
    include_directories: include_directories('.'),
)
