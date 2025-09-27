set(srcs fec_codec.cpp fec.cpp safe_printf.cpp structures.cpp crc.cpp)

idf_component_register(SRCS "${srcs}"
                    INCLUDE_DIRS .
                    REQUIRES esp_timer )

# Disable specific warnings for fec.cpp
set_source_files_properties(fec.cpp PROPERTIES COMPILE_FLAGS "-Wno-stringop-overflow")

