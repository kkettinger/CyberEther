project('soapybladerf', 'cpp', version: '0.4.2', default_options: ['cpp_std=c++11', 'optimization=2'])

private_cpp_args = []
interface_cpp_args = []
private_cpp_args += ['-Wno-unused-parameter']
interface_cpp_args += []

deps = [
  dependency('soapysdr', required: true),
  subproject(
    'libbladerf',
    required: true,
    default_options: [
      'default_library=static',
    ],
  ).get_variable('libbladerf_dep'),
]

soapybladerf_lib = library(
  'SoapyBladeRF',
  'bladeRF_Registration.cpp',
  'bladeRF_Settings.cpp',
  'bladeRF_Streaming.cpp',
  cpp_args: private_cpp_args,
  dependencies: deps,
  include_directories: ['.'],
  install: true,
)

soapybladerf_dep = declare_dependency(
  include_directories: ['.'],
  compile_args: interface_cpp_args,
  dependencies: deps,
  link_with: soapybladerf_lib,
)
