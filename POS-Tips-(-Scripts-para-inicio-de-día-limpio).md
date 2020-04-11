update bo.controlInicioFinDeDia set finDiaRealizado = 1 where fechaOperacion = cast(getdate()-1 as date)
delete from bo.controliniciofindedia where fechaoperacion = cast(getdate() as date)
--select * from pos.venControlCajaReg
update pos.venControlCajaReg set fechaOperacion = cast(getdate()-1 as date) --dia de ayer
--update pos.venControlCajaReg set fechaOperacion = '20200408'
update caja3.posmilano.pos.venControlCajaReg set fechaOperacion = cast(getdate()-1 as date) --dia de ayer
delete from caja3.posmilano.pos.vencontrollocaliniciofindedia where id = 2
go
update caja1.posmilano.pos.venControlCajaReg set fechaOperacion = cast(getdate()-1 as date) --dia de ayer
delete from caja1.posmilano.pos.vencontrollocaliniciofindedia where id = 2
go
update caja2.posmilano.pos.venControlCajaReg set fechaOperacion = cast(getdate()-1 as date) --dia de ayer
delete from caja2.posmilano.pos.vencontrollocaliniciofindedia where id = 2

delete from pos.venCortesFinalesReg where CAST(fecha as date) = CAST(getdate() as date)
delete from pos.venCortesParcialesReg where CAST(fecha as date) = CAST(getdate() as date)


select * from pos.cnfConfiguracionSucursalLocalCnf
select * from pos.cnfConfiguracionCajaLocalCnf

select * FROM [pos].[cnfConfiguracionSucursalLocalCnf]  

SELECT @CodigoCaja = codigoCaja FROM [pos].[cnfConfiguracionCajaLocalCnf]  


update pos.cnfConfiguracionCajaLocalCnf set codigoCaja = 2

update pos.cnfConfiguracionSucursalLocalCnf set codigoEmpleado = 1


update pos.venControlCajaReg set fechaOperacion = cast(getdate()-1 as date) --dia de ayer
delete from pos.vencontrollocaliniciofindedia where id = 2

select * from config