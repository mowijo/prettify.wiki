```cpp
connection = new QModbusTcpServer(this);
connection->setConnectionParameter(QModbusDevice::NetworkAddressParameter, "192.168.0.111");
connection->setServerAddress( 1 );
connection->setConnectionParameter(QModbusDevice::NetworkPortParameter, 12345);

connect(connection, &QModbusServer::dataWritten, this, &Rtu::handleReceivedData);
connect(connection, &QModbusServer::stateChanged, this, &Rtu::onStateChanged);
connect(connection, &QModbusServer::errorOccurred, this, &Rtu::handleDeviceError);

QModbusDataUnitMap reg;
reg.insert(QModbusDataUnit::Coils,            { QModbusDataUnit::Coils, 0, 10 });
reg.insert(QModbusDataUnit::DiscreteInputs,   { QModbusDataUnit::DiscreteInputs, 0, 20 });
reg.insert(QModbusDataUnit::InputRegisters,   { QModbusDataUnit::InputRegisters, 20, 10 });
reg.insert(QModbusDataUnit::HoldingRegisters, { QModbusDataUnit::HoldingRegisters, 40, 2 });

connection->setMap(reg);
connection->connectDevice();
```