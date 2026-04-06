Tôi đang viết code lớp sau:
using SV22T1020240.DataLayers.Interfaces;
using SV22T1020240.DataLayers.SQLServer;
using SV22T1020240.Models.Common;
using SV22T1020240.Models.Partner;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SV22T1020240.BusinessLayers
{
    /// <summary>
    /// cung cao các tính năng xử lý dữ liệu liên quan đến đối tác của hệ thống 
    /// bao gồm: supplier, customer, shipper 
    /// </summary>
    public static class PartnerDataService
    {
        private static readonly IGenericRepository<Supplier> supplierDB;
        private static readonly IGenericRepository<Shipper> shipperDB;
        private static readonly IGenericRepository<Customer> customerDB;
        /// <summary>
        /// constructor 
        /// </summary>
        static PartnerDataService()
        {
            supplierDB = new SupplierRepository(Configuration.ConnectionString);
            shipperDB = new ShipperRepository(Configuration.ConnectionString);
            customerDB = new CustomerRepository(Configuration.ConnectionString);
        }
        //== cac chung nang lien quan den nha cung cap
        public static async Task<PagedResult<Supplier>> ListSupplierAsync(PaginationSearchInput input)
        {
            return await supplierDB.ListAsync(input);
        }
        public static async Task<Supplier?> GetSupplierAsync(int SupplierID)
        {
            return await supplierDB.GetAsync(SupplierID);
        }
        public static async Task<int> AddSupplierAsync(Supplier supplier)
        {
            //TODO: kiem tra tinh hop le cua du lieu truoc khi them moi
            return await supplierDB.AddAsync(supplier);
        }
        public static async Task<bool> UpdateSupplierAsync(Supplier supplier)
        {
            //TODO: kiem tra tinh hop le cua du lieu truoc khi cap nhat
            return await supplierDB.UpdateAsync(supplier);
        }
        public static async Task<bool> DeleteSupplierAsync(int SupplierID)
        {
            if (await supplierDB.IsUsedAsync(SupplierID))
                return false;
            return await supplierDB.DeleteAsync(SupplierID);
        }
        public static async Task<bool> IsUsedSupplierAsync(int SupplierID)
        {
            return await supplierDB.IsUsedAsync(SupplierID);
        }


        //== cac chung nang lien quan den nguoi giao hang


        //== cac chung nang lien quan den khach hang
    }
}
hãy viết đầy đủ các chức năng còn lại cho shipper và customer như đối với supplier. viết đầy đủ summary. xuất đầy đủ toàn bộ class  