project('libbladerf', 'c', version: '2.6.0', default_options: ['c_std=gnu11', 'optimization=2', 'warning_level=0'])

# Meson port of host/libraries/libbladeRF (plus the ad936x support library
# from host/common/thirdparty/ad936x) with the libusb backend enabled.

is_linux = target_machine.system() == 'linux'
is_osx = target_machine.system() == 'darwin'

if not is_linux and not is_osx
    error('The libbladerf subproject currently supports Linux and macOS only.')
endif

cc = meson.get_compiler('c')

thread_dep = dependency('threads')

usb_dep = subproject(
    'libusb',
    required: true,
    default_options: [
        'default_library=static',
        'examples=false',
        'tests=false',
    ],
).get_variable('libusb_dep')

no_os_dep = subproject(
    'no-os',
    required: true,
    default_options: [
        'default_library=static',
    ],
).get_variable('no_os_dep')

#
# Generated headers (upstream produces these with CMake configure_file).
#

host_conf = configuration_data()
host_conf.set('BLADERF_OS_LINUX', is_linux)
host_conf.set('BLADERF_OS_FREEBSD', false)
host_conf.set('BLADERF_OS_OSX', is_osx)
host_conf.set('BLADERF_OS_WINDOWS', false)
host_conf.set('BLADERF_BIG_ENDIAN', target_machine.endian() == 'big')
host_conf.set('HAVE_CLOCK_GETTIME', cc.has_function('clock_gettime'))

host_config_h = configure_file(
    input: 'host' / 'common' / 'include' / 'host_config.h.in',
    output: 'host_config.h',
    format: 'cmake@',
    configuration: host_conf,
)

version_parts = meson.project_version().split('.')
version_conf = configuration_data()
version_conf.set('VERSION', meson.project_version())
version_conf.set('VERSION_INFO_MAJOR', version_parts[0])
version_conf.set('VERSION_INFO_MINOR', version_parts[1])
version_conf.set('VERSION_INFO_PATCH', version_parts[2])

version_h = configure_file(
    input: 'host' / 'libraries' / 'libbladeRF' / 'src' / 'version.h.in',
    output: 'version.h',
    format: 'cmake@',
    configuration: version_conf,
)

# Generates backend/backend_config.h in the build directory.
subdir('gen/backend')

#
# Include directories and compile arguments.
#

libbladerf_private_inc_lst = [
    '.',
    'gen',
    'host' / 'libraries' / 'libbladeRF' / 'include',
    'host' / 'libraries' / 'libbladeRF' / 'src',
    'host' / 'common' / 'include',
    'firmware_common',
    'fpga_common' / 'include',
]

if is_osx
    libbladerf_private_inc_lst += ['host' / 'common' / 'include' / 'osx']
endif

libbladerf_private_inc = include_directories(libbladerf_private_inc_lst)

private_c_args = [
    '-DNUAND_MODIFICATIONS=1',
    '-DLOGGING_ENABLED',
    '-DHAVE_LIBUSB_GET_VERSION',
    '-DLIBBLADERF_SEARCH_PREFIX="' + get_option('prefix') + '"',
    '-fvisibility=hidden',
    '-Wno-unused-parameter',
    # host/common/src/sha256.c intentionally mirrors the OpenSSL SHA256_*
    # API. That collides at link time when libbladeRF and a static OpenSSL
    # end up in the same binary, so rename the internal symbols.
    '-DSHA256_Init=bladerf_SHA256_Init',
    '-DSHA256_Update=bladerf_SHA256_Update',
    '-DSHA256_Final=bladerf_SHA256_Final',
]

if is_linux
    private_c_args += ['-DENABLE_USB_DEV_RESET_ON_OPEN=1']
endif

#
# ad936x support library (AD936x RFIC driver for the bladeRF 2.0 micro).
#

ad936x_c_args = [
    '-DNUAND_MODIFICATIONS=1',
    '-Os',
]

if is_osx
    ad936x_c_args += ['-Wno-absolute-value']
else
    ad936x_c_args += ['-Wno-unused-but-set-variable']
endif

ad936x_platform_dir = 'thirdparty' / 'analogdevicesinc' / 'no-OS_local' / 'platform_bladerf2'

ad936x_lib = static_library(
    'ad936x',
    ad936x_platform_dir / 'platform.c',
    ad936x_platform_dir / 'adc_core.c',
    ad936x_platform_dir / 'dac_core.c',
    'fpga_common' / 'src' / 'ad936x_params.c',
    c_args: ad936x_c_args,
    include_directories: [
        libbladerf_private_inc,
        include_directories(ad936x_platform_dir),
    ],
    dependencies: [no_os_dep, thread_dep],
)

#
# libbladeRF itself.
#

libbladerf_sources = [
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'backend' / 'backend.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'backend' / 'usb' / 'nios_access.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'backend' / 'usb' / 'nios_legacy_access.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'backend' / 'usb' / 'usb.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'backend' / 'usb' / 'libusb.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'driver' / 'spi_flash.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'driver' / 'fx3_fw.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'driver' / 'fpga_trigger.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'driver' / 'si5338.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'driver' / 'ina219.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'driver' / 'dac161s055.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'driver' / 'smb_clock.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'board.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf1' / 'bladerf1.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf1' / 'capabilities.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf1' / 'compatibility.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf1' / 'calibration.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf1' / 'flash.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf1' / 'image.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf2' / 'bladerf2.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf2' / 'capabilities.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf2' / 'common.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf2' / 'compatibility.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf2' / 'rfic_fpga.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'board' / 'bladerf2' / 'rfic_host.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'expansion' / 'xb100.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'expansion' / 'xb200.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'expansion' / 'xb300.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'streaming' / 'async.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'streaming' / 'sync.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'streaming' / 'sync_worker.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'helpers' / 'timeout.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'helpers' / 'file.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'helpers' / 'version.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'helpers' / 'wallclock.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'helpers' / 'interleave.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'helpers' / 'configfile.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'init_fini.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'devinfo.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'device_calibration.c',
    'host' / 'libraries' / 'libbladeRF' / 'src' / 'bladerf.c',
    'host' / 'common' / 'src' / 'sha256.c',
    'host' / 'common' / 'src' / 'conversions.c',
    'host' / 'common' / 'src' / 'log.c',
    'host' / 'common' / 'src' / 'parse.c',
    'host' / 'common' / 'src' / 'range.c',
    'fpga_common' / 'src' / 'lms.c',
    'fpga_common' / 'src' / 'band_select.c',
    'fpga_common' / 'src' / 'ad936x_helpers.c',
    'fpga_common' / 'src' / 'bladerf2_common.c',
]

if is_osx and not cc.has_function('clock_gettime')
    libbladerf_sources += ['host' / 'common' / 'src' / 'osx' / 'clock_gettime.c']
endif

# Headers only: the AD936x sources themselves are compiled once, into
# ad936x_lib above. Depending on the full no_os_dep here would compile
# them a second time and cause duplicate symbols.
no_os_headers_dep = no_os_dep.partial_dependency(includes: true, compile_args: true)

libbladerf_lib = static_library(
    'bladeRF',
    libbladerf_sources,
    c_args: private_c_args,
    include_directories: [
        libbladerf_private_inc,
        include_directories(ad936x_platform_dir),
    ],
    dependencies: [no_os_headers_dep, usb_dep, thread_dep],
)

libbladerf_dep = declare_dependency(
    include_directories: include_directories('host' / 'libraries' / 'libbladeRF' / 'include'),
    link_with: [libbladerf_lib, ad936x_lib],
    dependencies: [usb_dep, thread_dep],
)
