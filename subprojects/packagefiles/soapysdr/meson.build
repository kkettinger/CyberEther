project('soapysdr', 'cpp', version: '0.8.1', default_options: ['cpp_std=c++11', 'optimization=2'])

private_cpp_args = []
interface_cpp_args = []
private_cpp_args += ['-DSOAPY_SDR_DLL_EXPORTS']
interface_cpp_args += ['-DSOAPY_SDR_DLL_EXPORTS']

# Upstream generates Modules.cpp and Version.cpp from CMake templates.
# Substitute the placeholders here; compiling the .in.cpp files raw bakes
# literal '@SOAPY_SDR_ROOT@' strings into the module search paths and
# version reporting.
soapysdr_conf = configuration_data()
soapysdr_conf.set('SOAPY_SDR_ROOT', get_option('prefix'))
soapysdr_conf.set('SOAPY_SDR_ROOT_ENV', 'SOAPY_SDR_ROOT')
soapysdr_conf.set('CMAKE_INSTALL_LIBDIR', 'lib')
soapysdr_conf.set('SOAPY_SDR_VERSION', meson.project_version())
if target_machine.system().startswith('windows')
  soapysdr_conf.set('MODULE_EXT', '.dll')
else
  soapysdr_conf.set('MODULE_EXT', '.so')
endif

soapysdr_modules_cpp = configure_file(
  input: 'lib/Modules.in.cpp',
  output: 'Modules.cpp',
  format: 'cmake@',
  configuration: soapysdr_conf,
)

soapysdr_version_cpp = configure_file(
  input: 'lib/Version.in.cpp',
  output: 'Version.cpp',
  format: 'cmake@',
  configuration: soapysdr_conf,
)

soapysdr_lib = library(
  'SoapySDR',
  'lib/ConverterRegistry.cpp',
  'lib/ConvertersC.cpp',
  'lib/DefaultConverters.cpp',
  'lib/Device.cpp',
  'lib/DeviceC.cpp',
  'lib/Errors.cpp',
  'lib/ErrorsC.cpp',
  'lib/Factory.cpp',
  'lib/FactoryC.cpp',
  'lib/Formats.cpp',
  'lib/FormatsC.cpp',
  'lib/Logger.cpp',
  'lib/LoggerC.cpp',
  soapysdr_modules_cpp,
  'lib/ModulesC.cpp',
  'lib/NullDevice.cpp',
  'lib/Registry.cpp',
  'lib/TimeC.cpp',
  'lib/Types.cpp',
  'lib/TypesC.cpp',
  soapysdr_version_cpp,
  'lib/VersionC.cpp',
  cpp_args: private_cpp_args,
  include_directories: 'include',
  install: true,
)

soapysdr_dep = declare_dependency(
  include_directories: 'include',
  compile_args: interface_cpp_args,
  link_with: soapysdr_lib,
)

install_subdir('include/SoapySDR', install_dir: get_option('includedir'))
