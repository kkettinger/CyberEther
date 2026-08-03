# Sources include this as "backend/backend_config.h", so it is generated
# inside a backend/ directory that is reachable through the gen/ include path.
backend_conf = configuration_data()
backend_conf.set('ENABLE_BACKEND_USB', true)
backend_conf.set('ENABLE_BACKEND_LIBUSB', true)

backend_config_h = configure_file(
    input: '..' / '..' / 'host' / 'libraries' / 'libbladeRF' / 'src' / 'backend' / 'backend_config.h.in',
    output: 'backend_config.h',
    format: 'cmake',
    configuration: backend_conf,
)
