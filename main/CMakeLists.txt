set(MAIN_SRCS
    "espd.c"
    "espd_config_file.c"
    "espd_gpio_peripherals.c"
    "espd_usb.c"
    "espd_pd_io.c"
    "pd_lseek64_compat.c"
    "pd_posix_file_compat.c"
    "espd_pd_control.c"
    "espd_storage.c"
    "espd_sync_io.c"
    "espd_dev.c"
    "pdmain.c"
    "espdsp_osc_override.c"
    "pd_cputime_compat.c"
    "../pd/src/g_canvas.c"
    "../pd/src/g_graph.c"
    "../pd/src/g_text.c"
    "../pd/src/g_rtext.c"
    "../pd/src/g_array.c"
    "../pd/src/g_bang.c"
    "../pd/src/g_template.c"
    "../pd/src/g_io.c"
    "../pd/src/g_scalar.c"
    "../pd/src/g_all_guis.c"
    "../pd/src/g_mycanvas.c"
    "../pd/src/g_numbox.c"
    "../pd/src/g_radio.c"
    "../pd/src/g_guiconnect.c"
    "../pd/src/g_readwrite.c"
    "../pd/src/g_clone.c"
    "../pd/src/g_slider.c"
    "../pd/src/g_toggle.c"
    "../pd/src/g_vumeter.c"
    "../pd/src/m_pd.c"
    "../pd/src/m_class.c"
    "../pd/src/m_obj.c"
    "../pd/src/m_atom.c"
    "../pd/src/m_memory.c"
    "../pd/src/m_binbuf.c"
    "../pd/src/s_net.c"
    "../pd/src/s_print.c"
    "../pd/src/s_utf8.c"
    "../pd/src/d_ugen.c"
    "../pd/src/d_resample.c"
    "../pd/src/d_soundfile.c"
    "../pd/src/d_soundfile_wave.c"
    "../pd/src/d_soundfile_aiff.c"
    "../pd/src/d_soundfile_caf.c"
    "../pd/src/d_soundfile_next.c"
    "../pd/src/d_global.c"
    "../pd/src/d_osc.c"
    "../pd/src/d_ctl.c"
    "../pd/src/d_arithmetic.c"
    "../pd/src/d_array.c"
    "../pd/src/d_dac.c"
    "../pd/src/d_delay.c"
    "../pd/src/d_filter.c"
    "../pd/src/d_math.c"
    "../pd/src/d_fft.c"
    "../pd/src/d_fft_fftsg.c"
    "../pd/src/d_misc.c"
    "../pd/src/x_arithmetic.c"
    "../pd/src/x_connective.c"
    "../pd/src/x_file.c"
    "../pd/src/x_interface.c"
    "../pd/src/x_misc.c"
    "../pd/src/x_net.c"
    "../pd/src/x_time.c"
    "../pd/src/x_acoustics.c"
    "../pd/src/x_gui.c"
    "../pd/src/x_array.c"
    "../pd/src/x_scalar.c"
    "../pd/src/x_text.c"
    "../pd/src/x_list.c"
    "../pd/src/x_vexp.c"
    "../pd/src/x_vexp_fun.c"
    "../pd/src/x_vexp_if.c"
    "../pd/src/s_inter_gui.c"
)

# FIXME: remove these warning suppression flags once Pd is fixed
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -DPD -DHAVE_UNISTD_H -DHAVE_ALLOCA_H -DPD_HEADLESS -DPD_INTERNAL -DSYMTABHASHSIZE=512 -DSTUPID_SORT -Wno-unused-variable -Wno-unused-but-set-variable -Wno-unused-function -Wno-format -Wno-stringop-truncation -Wno-unused-const-variable -Wno-parentheses -Wno-maybe-uninitialized -Wno-unused-label -Wno-char-subscripts -Wno-cast-function-type -Wno-compare-distinct-pointer-types -Wno-cpp -Wno-empty-body -Wno-type-limits -Wno-unterminated-string-initialization -Wno-missing-field-initializers -Wno-implicit-fallthrough")

set(MAIN_REQUIRES
    console
    driver
    esp_adc
    nvs_flash
    spi_flash
    esp_partition
    fatfs
    wear_levelling
    esp_timer
    esp_event
    esp_netif
    esp_driver_ledc
    esp_driver_i2s
    esp_driver_i2c
    esp_driver_rmt
    esp_driver_gpio
    esp_driver_uart
    esp_driver_dac
    lwip
    pthread
    sock_utils
    espd_integration
    espd_boards
)

idf_component_register(
    SRCS ${MAIN_SRCS}
    INCLUDE_DIRS "." "../wifi"
    REQUIRES ${MAIN_REQUIRES}
)

if(CONFIG_ESPD_USE_USB_OTG)
    idf_component_optional_requires(PRIVATE esp_tinyusb espressif__esp_tinyusb
        esp_partition esp_driver_usb_serial_jtag)
    if(CONFIG_ESPD_USE_USB_MIDI_HOST)
        idf_component_optional_requires(PRIVATE usb_host espressif__usb)
    endif()
endif()

if(CONFIG_ESPD_USE_USB_MIDI OR CONFIG_ESPD_DEV_CDC_SYNC)
    target_sources(${COMPONENT_LIB} PRIVATE "espd_usb_descriptors.c")
endif()

if(CONFIG_ESPD_USE_USB_MIDI)
    target_sources(${COMPONENT_LIB} PRIVATE
        "espd_midi.c"
        "../pd/src/s_midi.c"
        "../pd/src/x_midi.c"
    )
    # Pd MIDI: heap queues avoid ~64 KiB internal BSS (P4 SMP boot with s_midi+x_midi).
    set_source_files_properties(../pd/src/s_midi.c
        PROPERTIES COMPILE_DEFINITIONS "PD_MIDI_DYNAMIC_QUEUES")
endif()

if(CONFIG_ESPD_USE_USB_MIDI_HOST)
    target_sources(${COMPONENT_LIB} PRIVATE "espd_usb_host_midi.c")
endif()

if(CONFIG_ESPD_DEV_SERIAL_SYNC)
    idf_component_optional_requires(PRIVATE esp_driver_usb_serial_jtag)
endif()

if(CONFIG_ESPD_WIFI_AP_SYNC)
    idf_component_optional_requires(PRIVATE esp_https_server)
    target_sources(${COMPONENT_LIB} PRIVATE "espd_dev_wifi.c" "espd_dev_http.c")
    set(_devconsole_dir "${CMAKE_CURRENT_SOURCE_DIR}/device_console")
    target_add_binary_data(${COMPONENT_LIB} "${_devconsole_dir}/index.html" BINARY RENAME_TO "index.html")
    target_add_binary_data(${COMPONENT_LIB} "${_devconsole_dir}/app.js" BINARY RENAME_TO "app.js")
    target_add_binary_data(${COMPONENT_LIB} "${_devconsole_dir}/certs/servercert.pem" TEXT RENAME_TO "servercert.pem")
    target_add_binary_data(${COMPONENT_LIB} "${_devconsole_dir}/certs/prvtkey.pem" TEXT RENAME_TO "prvtkey.pem")
endif()

if(CONFIG_ESPD_USE_WIFI)
    target_sources(${COMPONENT_LIB} PRIVATE "../wifi/wifi.c" "../wifi/net.c")
    idf_component_get_property(_main_lib main COMPONENT_LIB)
    target_link_libraries(${_main_lib} PRIVATE idf::esp_wifi)
    if(CONFIG_ESP_WIFI_REMOTE_ENABLED)
        idf_component_optional_requires(PRIVATE espressif__esp_hosted)
        # esp_hosted auto-inits from a constructor (WHOLE_ARCHIVE force-link) that
        # runs before app_main and hangs talking to the C6 over SDIO on the P4-NANO.
        # Wrap the symbol so the early call is a no-op; wifi_ensure_hosted() (wifi.c)
        # opens the gate and runs the real init from app_main. Keeps esp_hosted a
        # stock, unpatched managed component.
        idf_build_set_property(LINK_OPTIONS "-Wl,--wrap=esp_hosted_init" APPEND)
        target_link_options(${_main_lib} PRIVATE "-Wl,--wrap=esp_hosted_init")
    endif()
endif()

if(CONFIG_ESPD_AUDIO_BACKEND_BSP_CODEC STREQUAL "y")
    target_sources(${COMPONENT_LIB} PRIVATE "espd_audio_codec.c")
    # esp-bsp creates its I2S channels with I2S_CHANNEL_DEFAULT_CONFIG (6 x 240).
    # __wrap_i2s_new_channel (espd_audio_codec.c) applies the espd DMA sizing
    # (espd_runtime_config.h / config.txt). Project-wide so the BSP's call binds.
    idf_build_set_property(LINK_OPTIONS "-Wl,--wrap=i2s_new_channel" APPEND)
elseif(CONFIG_ESPD_AUDIO_BACKEND_GENERIC_I2S STREQUAL "y")
    target_sources(${COMPONENT_LIB} PRIVATE "espd_audio_generic.c")
elseif(CONFIG_ESPD_AUDIO_BACKEND_DAC STREQUAL "y")
    target_sources(${COMPONENT_LIB} PRIVATE "espd_audio_dac.c")
endif()

if(CONFIG_ESPD_USE_I2C)
    target_sources(${COMPONENT_LIB} PRIVATE "espd_i2c.c" "espd_pd_i2c.c")
endif()

if(CONFIG_ESPD_USE_PULSE)
    target_sources(${COMPONENT_LIB} PRIVATE "espd_pulse.c" "espd_pd_pulse.c")
endif()

if(CONFIG_ESPD_USE_ESPNOW)
    target_sources(${COMPONENT_LIB} PRIVATE "espd_now.c" "espd_pd_now.c")
    idf_component_optional_requires(PRIVATE esp_wifi esp_now)
endif()

idf_component_get_property(_espd_main_lib ${COMPONENT_NAME} COMPONENT_LIB)

# Ooura FFT in pd/src/d_fft_fftsg.c: default FFTFLT is double; use float IRAM.
target_compile_definitions(${_espd_main_lib} PRIVATE "FFTFLT=float")

# Optimize network buffer size: 8KB when WiFi is enabled (generous for Pd networking),
# 512 bytes when WiFi is disabled (minimal, won't be used without WiFi stack)
if(CONFIG_ESPD_USE_WIFI)
    target_compile_definitions(${_espd_main_lib} PRIVATE "NET_MAXPACKETSIZE=8192")
else()
    target_compile_definitions(${_espd_main_lib} PRIVATE "NET_MAXPACKETSIZE=512")
endif()

# Aggressive math optimization for DSP hot paths. -ffast-math allows the
# compiler to reassociate, fold reciprocals, drop spurious double promotions
# (e.g. `1. - frac` in cubic interpolators), and assume no NaN/Inf. Safe here:
#   - PD_BIGORSMALL() is a bit-pattern union check, not a FP compare
#   - none of these files rely on errno or isnan/isinf/fpclassify
# Scope is just the per-sample DSP files; non-audio-rate code keeps strict math.
set_source_files_properties(
    "espdsp_osc_override.c"
    "../pd/src/d_arithmetic.c"
    "../pd/src/d_array.c"
    "../pd/src/d_ctl.c"
    "../pd/src/d_delay.c"
    "../pd/src/d_fft.c"
    "../pd/src/d_fft_fftsg.c"
    "../pd/src/d_filter.c"
    "../pd/src/d_global.c"
    "../pd/src/d_math.c"
    "../pd/src/d_misc.c"
    "../pd/src/d_osc.c"
    "../pd/src/d_resample.c"
    PROPERTIES COMPILE_OPTIONS "-ffast-math;-fno-math-errno"
)
