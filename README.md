# I2C and SPI Protocol Implementations in Verilog

This repository contains Verilog implementations of two widely-used communication protocols: I2C (Inter-Integrated Circuit) and SPI (Serial Peripheral Interface). These implementations can be used as reference designs or integrated into larger FPGA/ASIC projects.

## Repository Structure

```
├── I2C/
│   ├── Master.v     # I2C Master implementation
│   ├── Slave.v      # I2C Slave implementation
│   └── tbmast.v     # Testbench for I2C Master
└── SPI/
    ├── Loopback.v     # SPI Loopback implementation
    ├── Loopback_tb.v  # Testbench for Loopback
    ├── Master.v       # SPI Master implementation
    ├── Master_tb.v    # Testbench for SPI Master
    └── Slave.v        # SPI Slave implementation
```

## I2C Protocol Implementation

The I2C implementation includes both master and slave modules with the following features:

### I2C Master Features:
- Standard I2C protocol support with START and STOP conditions
- Configurable data width (8-bit)
- Supports both read and write operations
- Address-based device selection (7-bit addressing)
- Acknowledgment handling
- Register-based data access

### Key Signals (Master):
- `clk`: System clock input
- `sda`: Serial data line (bidirectional)
- `scl`: Serial clock line
- `address`: 7-bit slave address
- `rw`: Read/Write control signal
- `data`: Data input/output
- `register`: Register address for read/write operations

## SPI Protocol Implementation

The SPI implementation provides master and slave modules with comprehensive features:

### SPI Master Features:
- Configurable clock frequency
- Configurable data width (default 8-bit)
- Supports all four SPI modes (CPOL/CPHA configurations)
- Full-duplex communication
- Chip select control
- Parameterized design

### Key Parameters:
- `CLK_FREQUENCE`: System clock frequency (default: 50 MHz)
- `SPI_FREQUENCE`: SPI clock frequency (default: 5 MHz)
- `DATA_WIDTH`: Serial word length (default: 8 bits)
- `CPOL`: Clock polarity (0 or 1)
- `CPHA`: Clock phase (0 or 1)

### Key Signals (Master):
- `clk`: System clock input
- `rst_n`: Active-low reset
- `sclk`: SPI clock output
- `mosi`: Master Out Slave In data line
- `miso`: Master In Slave Out data line
- `cs_n`: Chip select (active low)
- `start`: Start transmission signal
- `finish`: Transmission complete signal
- `data_in`: Data to be transmitted
- `data_out`: Received data

## Usage

### For I2C:
1. Instantiate the master module in your design
2. Connect the required signals
3. Set the address and R/W bit
4. Start communication by toggling the START condition

### For SPI:
1. Configure the parameters according to your requirements
2. Instantiate the master module
3. Assert the start signal to begin transmission
4. Wait for the finish signal to confirm completion

## Testing

The repository includes testbenches for both protocols:
- `tbmast.v` for I2C Master testing
- `Master_tb.v` and `Loopback_tb.v` for SPI testing

## Contributing

Feel free to contribute to this project by:
1. Forking the repository
2. Creating your feature branch
3. Committing your changes
4. Pushing to your branch
5. Creating a Pull Request

## License

This project is available for use under open-source terms. Please check the license file for more details.

## Contact

For any queries or suggestions, please open an issue in the repository.